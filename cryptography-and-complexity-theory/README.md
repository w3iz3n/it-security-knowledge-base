# Cryptography & Complexity Theory

密码学与计算复杂性理论

## Table of Contents

- [Notation](#记号表)
- [01. Encryption and One-Way Functions](#01-encryption-and-one-way-functions) — 加密与单向性
- [02. Computation Models and Negligible Functions](#02-computation-models-and-negligible-functions) — 计算模型与可忽略函数
- [03. Indistinguishability and Hybrid Arguments](#03-indistinguishability-and-hybrid-arguments) — 不可区分性与混合论证
- [04. Encryption to OWF and Polynomial Complexity](#04-encryption-to-owf-and-polynomial-complexity) — 加密推出 OWF；P、BPP 与 P/poly
- [05. NP, co-NP and Karp Reductions](#05-np-co-np-and-karp-reductions) — NP、co-NP 与 Karp 归约
- [06. Factoring and Complexity-Theoretic OWF](#06-factoring-and-complexity-theoretic-owf) — 整数分解与复杂性 OWF
- [07. Decision vs. Search and Hardcore Bits](#07-decision-vs-search-and-hardcore-bits) — 判定与搜索；RSA 与硬核位
- [08. Goldreich-Levin Theorem](#08-goldreich-levin-theorem) — GL 定理
- [09. Minicrypt, PRG and PRF](#09-minicrypt-prg-and-prf) — Minicrypt、PRG 与 PRF
- [10. Digital Signatures and CAP Reductions](#10-digital-signatures-and-cap-reductions) — 数字签名与 CAP 归约
- [11. Meta-Reductions and Schnorr Signatures](#11-meta-reductions-and-schnorr-signatures) — 元归约与 Schnorr 签名
- [12. Relativizing Reductions and Key Exchange](#12-relativizing-reductions-and-key-exchange) — 相对化归约、密钥交换与 Merkle 谜题
- [13. Random Oracles and One-Wayness](#13-random-oracles-and-one-wayness) — 随机预言机与单向性
- [14. Black-Box Barriers to Key Exchange](#14-black-box-barriers-to-key-exchange) — OWF 到 KE 的黑盒障碍
- [Summary of Results](#summary-of-results)
- [References](#references)

## 记号表

| 记号 | 含义 |
|:--|:--|
| $n$ 或 $\lambda$ | 安全参数（security parameter） |
| $1^n$ | 一元编码，使算法输入长度至少为 $n$ |
| $U_n$ | $\{0,1\}^n$ 上均匀随机变量 |
| $x\leftarrow X$ | 从分布 $X$ 采样；$x\leftarrow U_n$ 为均匀采样 |
| $x\Vert y$, $x\oplus y$ | 字符串连接、按位异或 |
| $\mathrm{negl}(n)$ | 可忽略函数 |
| $\stackrel{d}{=},\approx_s,\approx_c$ | 同分布、统计不可区分、计算不可区分 |
| DPT / PPT | 确定性 / 概率多项式时间 |
| $A^O$ | 算法 $A$ 可查询预言机 $O$ |
| $L\le_m^p K$ | $L$ 到 $K$ 的多项式时间多对一归约 |
| $L\le_T^p K$ | $L$ 到 $K$ 的多项式时间 Turing 归约 |

## 01. Encryption and One-Way Functions

### 1.1 为什么密码学需要计算复杂性？

设 Alice 和 Bob 预共享密钥 $k$，消息为 $m$。Alice 计算 $c=\mathrm{Enc}(k,m)$，Bob 计算 $\mathrm{Dec}(k,c)=m$。他们的目的并非让密文无法被任何人破译，而是让资源受限的敌手即使获得密文，也无法有效获取消息信息。

One-Time Pad（一次一密）是信息论安全的经典例子：

$$
k\leftarrow U_\ell,\qquad c=k\oplus m,\qquad m=c\oplus k.
$$

每个 $\ell$ 位消息对应每个密文的概率都是 $2^{-\ell}$，只要密钥均匀随机且只使用一次，密文与消息独立。但是它需要与消息等长的密钥；重复使用同一个密钥时，$c_1\oplus c_2=m_1\oplus m_2$，安全性被破坏。

**Shannon 的信息论限制。** 在完全正确且完美保密的有限密钥对称加密中，密钥空间至少与消息空间一样大。若想用较短密钥加密较长消息，就必须放宽为计算安全或采用其他明确的安全模型。密码学的基本问题正是：是否存在正向计算容易、反向求解很困难的函数？

### 1.2 由加密构造单向函数的直觉

考虑确定性、完全正确的加密算法，密钥长 $n$ 位，消息长 $\ell>n$ 位。真实世界向敌手给出 $(c,m)$，随机世界给出 $(c,R)$，其中 $c=\mathrm{Enc}(k,m)$，而 $R$ 是独立均匀的 $\ell$ 位串。安全性要求这两个分布不能被高效区分。

构造 $f(k,m)=\mathrm{Enc}(k,m)\Vert m$。假设有算法能对任意输入 $f(k,m)$ 高效求出一个原像。对挑战 $c\Vert t$ 调用该算法，并检查输出是否确实映射回 $c\Vert t$。

对于真实分布，原像必然存在；对固定密文 $c$，每个密钥至多对应一个合法明文，因为解密完全正确。于是可能的明文集合 $\mathcal M_c$ 大小最多为 $2^n$：

$$
\Pr[R\in\mathcal M_c]\le 2^{n-\ell}\le \tfrac12.
$$

如果反演算法总能成功，区分优势至少为 $1/2$。这给出了一个初步反证。

**强单向性。** 上述仅证明不存在总是成功的高效反演算法，并未直接证明反演成功率可忽略。第四章通过独立重复把随机世界命中原像的概率压到 $2^{-n}$，再由安全性推出强单向性，并将加密随机性纳入函数输入。

### 1.3 单向函数（One-Way Function）

定义：函数 $f:\{0,1\}^*\to\{0,1\}^*$ 可在确定性多项式时间内计算，并且对任意 PPT 敌手 $A$，存在可忽略函数 $\mu$，使得

$$
\Pr_{x\leftarrow U_n,\,r}\big[f(A(1^n,f(x);r))=f(x)\big]\le \mu(n).
$$

要求返回值长度为 $n$（否则视为失败）。概率来自随机输入 $x$ 和敌手内部随机性 $r$。等价地，$A$ 应找到集合 $f^{-1}(f(x))\cap\{0,1\}^n$ 中任意一个元素，而不一定是原输入。

- 正向计算容易：存在 DPT 算法计算 $f(x)$。
- 反演困难：随机选择输入后，任何 PPT 算法只有可忽略的成功概率。
- 不要求单射或双射。若每个长度上的 $f_n$ 都是置换，则称为单向置换（one-way permutation, OWP）。

**例子与边界：** RSA 反演、离散对数和某些格问题是单向性候选的基础，而不是已无条件证明的 OWF。整数分解与 RSA 反演是不同困难假设；不能仅由“分解很难”无条件推导 RSA 反演很难。

### 1.4 Turing Machine 与电路

概率图灵机（probabilistic Turing machine）可抽象成输入带、工作带、输出带和只读随机带。固定随机串 $r$ 后，$M(x;r)$ 就是确定性计算；随机带均匀采样时，$M(x)$ 是随机变量。对多项式时间算法，实际只会读取有限且多项式数量的随机位。

Church–Turing thesis（丘奇–图灵论题）：直观意义上可有效计算的函数可以由图灵机计算。这是对有效可计算性的论题，不是所有实际计算都能被经典图灵机高效模拟的定理。

图灵机有有限描述 $\langle M\rangle$，可编码成字符串。通用图灵机 $U(\langle M\rangle,x)$ 模拟 $M(x)$；有限字符串集合可数，因此图灵机集合也是可数的。

布尔电路（Boolean circuit）是有向无环的逻辑门网络，从输入位及随机位计算输出。对每个输入长度 $n$ 允许使用不同电路 $C_n$，形成电路族 $C=(C_n)_{n\ge 1}$。uniform（统一）电路族可由一台图灵机根据 $1^n$ 生成描述，非统一电路族则不要求有效生成。

## 02. Computation Models and Negligible Functions

### 2.1 图灵机与电路的关系

图灵机与电路族具有以下关系。

1. 每个总停机的图灵机可以由电路族实现。对长度 $n$，将它最长的运行时间 $t(n)$ 展开成计算层，每层模拟状态、带内容和读写头的更新。若原算法运行时间是多项式，电路大小也可为多项式（具体模拟开销取决于模型）。
2. 由图灵机可生成描述的 uniform 电路族，可由图灵机先生成当前长度的电路，然后按拓扑顺序求值。若生成和求值都是多项式时间，则得到多项式时间算法。
3. 非统一电路族可由带建议（advice）的图灵机模拟：令 $z(n)$ 为 $C_n$ 的描述，机器读取 $x,z(|x|)$，然后求值。
4. 非统一电路族甚至能表示不可判定语言：取不可判定的一元语言 $L\subseteq\{1\}^*$，对每个 $n$ 将 $1^n\in L$ 的答案硬编码在只检查输入是否全为 1 的小电路中。统一算法无法计算这些硬编码答案。

最后一点不会推翻 Church–Turing thesis，因为电路族的描述生成可能不可计算。所有 TM 的集合可数，而任意无限电路族的集合可以不可数。

密码学采用 uniform PPT 或 non-uniform polynomial-size circuits 两种敌手模型。后一种允许针对每个安全参数有非统一建议，通常是更强的假设。

### 2.2 时间、空间与多项式大小

$T_M(x)$ 为机器处理 $x$ 的步骤数；最坏情况时间

$$
T_M(n)=\max_{|x|=n} T_M(x).
$$

概率机器的严格 PPT 定义还要求对所有随机带，运行时间都受同一个多项式界限制。空间复杂度类似，取计算中使用的工作带等空间最大值（具体计数约定可能因教材而异）。

DPT：deterministic polynomial time。PPT：probabilistic polynomial time。电路的大小由门数、输入输出线等衡量，通常采用多项式大小的概率电路族作为非统一 PPT 模型。

为什么经常把 $1^n$ 作为输入？考虑 $f(x)$ 仅输出 $x$ 的前 $\lceil\log_2 n\rceil$ 位。若算法只能运行 $\mathrm{poly}(|f(x)|)$ 时间，就可能来不及写出长度 $n$ 的原像。提供 $1^n$ 后，反演算法可在 $\mathrm{poly}(n)$ 时间内补齐任意后缀，因此这个函数当然不是单向函数。

### 2.3 可忽略函数（Negligible Function）

非负函数 $\varepsilon:\mathbb N\to\mathbb R_{\ge 0}$ 称为 negligible，如果

$$
\forall c>0\ \exists N\ \forall n\ge N:\quad \varepsilon(n)<n^{-c}.
$$

等价地，它最终小于任意正多项式的倒数。注意量词：$N$ 可以依赖于 $c$，因此不是要求有限 $n$ 也同时满足每一个界。

| 函数 | 是否可忽略 | 理由 |
|:--|:--|:--|
| $2^{-n}$ | 是 | 指数下降快于每个逆多项式 |
| $2^{-\sqrt n}$ | 是 | $\sqrt n$ 最终快于 $c\log n$ |
| $n^{-100}$ | 否 | 取 $c=101$ |
| $1/\log n$ | 否 | 下降慢于逆多项式 |
| $n^3 2^{-n}$ | 是 | 多项式倍数保持可忽略 |

性质：若 $\varepsilon,\varepsilon_1,\varepsilon_2$ 均 negligible，$q$ 是非负多项式，则 $q\varepsilon$、$\varepsilon_1+\varepsilon_2$ 也 negligible。若 $\delta$ 非可忽略且 $\varepsilon$ negligible，则 $\delta-\varepsilon$（用非负部分或绝对值处理）仍非可忽略。

证明加法封闭性：给定任意正多项式 $p$，分别以 $2p$ 作为界，各项最终不超过 $1/(2p(n))$，相加不超过 $1/p(n)$。乘法同理，选用 $pq$ 作为界。

### 2.4 多项式项求和的陷阱

需要注意，仅知道每个固定的 $\varepsilon_i(n)$ 都 negligible，不代表 $\sum_{i=1}^{t(n)}\varepsilon_i(n)$ 总是 negligible，即使 $t(n)=n$。

反例：令 $\varepsilon_i(n)=1$ 当 $n=i$，否则为 0。对于任何固定 $i$，从 $n>i$ 开始函数恒为零；然而

$$
\sum_{i=1}^n\varepsilon_i(n)=1.
$$

如果有一个共同的可忽略界 $\varepsilon(n)$，对所有 $i\le t(n)$ 均有 $\varepsilon_i(n)\le\varepsilon(n)$，则总和不超过 $t(n)\varepsilon(n)$，仍 negligible。这正是下一章多项式长度 Hybrid Argument 所需的统一性。

## 03. Indistinguishability and Hybrid Arguments

### 3.1 分布系综与统计距离

密码学通常研究一族随着安全参数变化的随机变量：$X=\{X_n\}_{n\ge1}$。可以将 $X_n$ 看成概率算法以 $1^n$ 为输入的输出。

对同一有限或可数支持集上的分布 $X_n,Y_n$，统计距离（statistical distance / total variation distance）定义为

$$
\Delta(X_n,Y_n)=\frac12\sum_z|\Pr[X_n=z]-\Pr[Y_n=z]|.
$$

等价地，

$$
\Delta(X_n,Y_n)=\max_{S}|\Pr[X_n\in S]-\Pr[Y_n\in S]|.
$$

证明：取集合 $S=\{z:p_X(z)\ge p_Y(z)\}$，正差总和等于负差绝对值总和，故等于 $L_1$ 距离的一半。任意其他集合都不能产生更大的概率差。

**例：均匀采样非二次幂区间。** 要均匀采样 $0,\dots,p-1$，取 $k=\lceil\log_2p\rceil$，随机采样 $k$ 位整数；若小于 $p$ 则接受，否则重试。单次失败概率不超过 $1/2$。最多重试 $n$ 次，仍失败则输出 $\bot$，与理想均匀分布的统计距离不超过 $2^{-n}$。这是如何将期望时间过程变成严格 PPT 的实际例子。

### 3.2 三种不可区分关系

| 关系 | 定义 | 敌手 |
|:--|:--|:--|
| 同分布 $X\stackrel{d}{=}Y$ | 每个输出概率完全相同 | 任意 |
| 统计不可区分 $X\approx_sY$ | $\Delta(X_n,Y_n)$ 可忽略 | 任意，甚至无界 |
| 计算不可区分 $X\approx_cY$ | 每个 PPT 区分器的优势可忽略 | PPT |

计算区分优势写为

$$
\mathrm{Adv}^{D}_{X,Y}(n)=|\Pr[D(1^n,X_n)=1]-\Pr[D(1^n,Y_n)=1]|.
$$

对于二值输出的 $D$，该优势正好等于 $D(X_n)$ 与 $D(Y_n)$ 的统计距离。

若改用挑战位实验：均匀选择 $b\in\{0,1\}$，给 $D$ 来自 $X$（$b=0$）或 $Y$（$b=1$）的样本，要求猜测 $b$，则在合适输出方向下 $\Pr[b'=b]-1/2=\mathrm{Adv}/2$。论文中的 advantage 定义可能相差因子 2，阅读证明时需统一。

关系链：同分布推出统计不可区分，统计不可区分推出计算不可区分。逆向通常不成立；安全 PRG 的输出只占全部长串的一小部分，统计距离可能接近 1，却计算不可区分。

### 3.3 后处理保持不可区分性

对任意概率映射 $T$，同分布经 $T$ 后仍同分布，并满足数据处理不等式

$$
\Delta(T(X_n),T(Y_n))\le \Delta(X_n,Y_n).
$$

因为对任何输出事件 $S$，其概率差可以写成输入概率差按 $w(z)=\Pr[T(z)\in S]\in[0,1]$ 的加权和，其绝对值不超过原始统计距离。

计算不可区分性则要求后处理也是 PPT：假设 PPT $D$ 区分 $T(X)$ 与 $T(Y)$，定义 $D'(z)=D(T(z))$，它也为 PPT，且具有相同优势。这与 $X\approx_cY$ 矛盾。若允许 $T$ 无界，就可以用穷举识别 PRG 的值域，结论不再成立。

### 3.4 混合论证（Hybrid Method）

目标：证明两个复杂分布 $H_0,H_t$ 计算不可区分。构造中间分布 $H_0,H_1,\dots,H_t$，每次只改变一个步骤或一个组件。

$$
|\Pr[D(H_0)=1]-\Pr[D(H_t)=1]|
$$

$$
\le\sum_{i=0}^{t-1}|\Pr[D(H_i)=1]-\Pr[D(H_{i+1})=1]|.
$$

若 $t$ 是固定常数且每对相邻 hybrids 不可区分，由有限和封闭性可得结论。若 $t=t(n)$ 是多项式，必须使用统一可构造的相邻分布归约，或共同可忽略上界。

**多项式混合定理。** 假设 $X\approx_cY$，存在统一 PPT 转换 $T(i,z)$，对于每个 $0\le i<t$，有

$$
T(i,X_n)\stackrel{d}{=}H_i,\quad T(i,Y_n)\stackrel{d}{=}H_{i+1}.
$$

构造区分器 $A(z)$：均匀取 $i\in\{0,\ldots,t-1\}$，计算 $D(T(i,z))$，直接返回其输出。令 $p_i=\Pr[D(H_i)=1]$。则

$$
\Pr[A(X_n)=1]-\Pr[A(Y_n)=1]=\frac1t\sum_{i=0}^{t-1}(p_i-p_{i+1})=\frac{p_0-p_t}{t}.
$$

故 $\mathrm{Adv}_D(H_0,H_t)=t\cdot\mathrm{Adv}_A(X,Y)$。若端点有不可忽略差异，则 $A$ 仍有不可忽略优势，矛盾。注意证明不需要找到某个最好索引，而是通过随机索引与 telescoping sum 实现 uniform 归约。

### 3.5 例：独立多样本

$H_i=(Y_1,\ldots,Y_i,X_{i+1},\ldots,X_t)$。在第 $i+1$ 个位置嵌入挑战样本，其余位置独立采样，即得到 $T$。如果 $X,Y$ 可高效采样且 $t$ 多项式，则 $X^{\otimes t}\approx_cY^{\otimes t}$。

**反例提醒：** 即使各坐标的边缘分布相同，也不能直接断言两个联合分布不可区分。例如 $(b,b)$ 与 $(b,1-b)$ 每一位都是均匀，但测试两位是否相等就可完美区分。混合必须保持所需的相关性。

## 04. Encryption to OWF and Polynomial Complexity

### 4.1 完整的加密到 OWF 归约

设对称加密方案 $\mathcal E=(\mathrm{KGen},\mathrm{Enc},\mathrm{Dec})$ 是 PPT，密钥长度 $\kappa(n)$，消息长度 $\ell(n)>\kappa(n)$，完全正确。密钥生成、加密的随机串分别记作 $r,s$。

定义两个分布：

- REAL：取 $k\leftarrow \mathrm{KGen}(1^n)$、$m\leftarrow U_{\ell(n)}$、$c\leftarrow\mathrm{Enc}(1^n,k,m)$，输出 $(c,m)$。
- FAKE：使用同样生成的 $c$，另取独立 $R\leftarrow U_{\ell(n)}$，输出 $(c,R)$。

若方案 IND-CPA 安全，则上述分布计算不可区分：用独立随机消息 $m,R$ 作挑战消息，将挑战密文与 $m$ 一同交给区分器。

先对方案作 $n$ 次独立重复，分别用独立密钥加密 $n$ 个消息块。复合密钥总长 $n\kappa(n)$，总明文长 $n\ell(n)$，至少长出 $n$ 位。由第三章的混合定理，REAL 与 FAKE 的 $n$ 个独立样本仍不可区分。

将所有必要随机串视为函数输入：

$$
f_n(r',s',m')=\mathrm{Enc}'(1^n,\mathrm{KGen}'(1^n;r'),m';s')\Vert m'.
$$

假设 PPT $A$ 能以不可忽略概率 $\delta(n)$ 反演 $f_n$。构造区分器 $D(c,t)$：

1. 调用 $w\leftarrow A(1^n,c\Vert t)$。
2. 若 $f_n(w)=c\Vert t$，输出 1，否则输出 0。

REAL 中 $D$ 成功概率为 $\delta(n)$。FAKE 中对于固定 $c$，完全正确性保证每个密钥至多对应一个明文，因此随机 $t$ 落在可解密明文集合的概率至多 $2^{-n}$。于是

$$
\mathrm{Adv}_D\ge \delta(n)-2^{-n},
$$

为不可忽略，矛盾。故 $f_n$ 是单向的函数族；通过常规编码、输入长度填充和安全参数转换，可写为单个 OWF 的形式。

这里没有声称所有信息论原语都蕴含 OWF：一次一密、信息论秘密分享等因不同安全要求或资源设定，不适用这个推导。

### 4.2 语言与 Promise Problem

复杂性理论将判定问题表示为语言 $L\subseteq\{0,1\}^*$。$x\in L$ 是 YES instance；否则为 NO instance。特征函数 $\chi_L(x)$ 在 YES 时为 1，否则为 0。补语言 $\overline L=\{0,1\}^*\setminus L$。

Promise problem 指两个不相交集合 $\Pi_Y,\Pi_N$，输入承诺位于它们的并集中。算法只需要在承诺范围内正确，范围外不作规定。这对近似问题和密码学的分布判别尤其重要。

### 4.3 P 与 BPP

$P$ 为由确定性多项式时间机器决定的语言：

$$
L\in P\iff\exists M\text{ DPT},\ \forall x:\ M(x)=\chi_L(x).
$$

$BPP$（bounded-error probabilistic polynomial time）要求存在 PPT 机器对每个输入以至少 $2/3$ 的概率正确。也可将 $2/3$ 换成 $1/2+1/p(|x|)$，其中 $p$ 是正多项式；重复独立执行并投票可将误差放大至指数小。

设 $X_i$ 是第 $i$ 次执行是否正确的 Bernoulli 随机变量，独立，期望至少 $1/2+\gamma$，其中 $\gamma\ge1/p(n)$。Hoeffding 不等式：

$$
\Pr\left[\frac1r\sum_{i=1}^rX_i-\mathbb E[X_i]\le-\gamma\right]\le e^{-2r\gamma^2}.
$$

要错误概率小于 $2^{-q(n)}$，取奇数 $r=O(p(n)^2q(n))$ 即可。Chernoff 乘法界给出（例：上尾 $\Pr[\sum X_i\ge(1+\eta)\mu]\le e^{-\mu\eta^2/3}$，$0<\eta\le1$）。

BPP 的错误率界针对每一个输入，而不是随机输入的平均正确率。$P\subseteq BPP$；是否相等是经典开放问题。

### 4.4 P/poly 与 Adleman 定理

$P/poly$ 是存在多项式长度 advice $z(n)$ 和 DPT 机器 $M$ 的语言类，满足对长度为 $n$ 的所有 $x$，

$$
M(x,z(n))=\chi_L(x),\quad |z(n)|\le\mathrm{poly}(n).
$$

等价地，它是由非统一多项式大小电路族决定的语言类。advice 依赖长度，不得依赖同长度的具体输入。

**定理：** $BPP\subseteq P/poly$（Adleman）。

证明：对 $L\in BPP$，先将每个 $n$ 位输入上的错误率压到 $2^{-n-1}$。设放大后的机器读 $s(n)$ 位随机串。随机选取一个 $r$。由 union bound 得

$$
\Pr_r[\exists x\in\{0,1\}^n:M(x;r)\ne\chi_L(x)]\le 2^n2^{-n-1}=\tfrac12.
$$

因此至少存在一个 $r_n$ 对所有 $n$ 位输入都正确；将其作为 advice 即可。证明只给存在性，不给有效寻找 $r_n$ 的算法，因此不推出 $BPP=P$。同一思路可得 $BPP/poly=P/poly$。$BPP$ 的语言都可判定，$P/poly$ 可含不可判定语言，因此这里是严格包含。

## 05. NP, co-NP and Karp Reductions

### 5.1 NP 的验证定义

$NP$（nondeterministic polynomial time）由具有多项式长度、可在 DPT 内验证的 YES 见证（witness）的语言组成：

$$
L\in NP\iff\exists V\text{ DPT},\ \exists p\text{ polynomial},
$$

$$
\forall x:\quad x\in L\iff\exists w,\ |w|\le p(|x|): V(x,w)=1.
$$

正确性包含两方向：YES 时至少一个 witness 可接受；NO 时所有 witness 都被拒绝。等价的非确定性图灵机观点是：接受当且仅当存在一条接受计算路径。非确定性不是概率随机性，不需要随机选到正确路径。

典型实例：

- 3-SAT：见证为满足所有子句的变量赋值；
- 3-Coloring：见证为顶点颜色，验证相邻顶点不同色；
- Hamiltonian Cycle：见证为遍历每个顶点恰一次并回到起点的环；
- 判定 TSP：见证为权重不超过给定阈值的巡回路径；
- 公钥加密关系：$L=\{(pk,c):\exists r,\ c=\mathrm{Enc}(pk,1;r)\}$，随机串 $r$ 为见证（假设编码和随机串长度有多项式界）。

$P\subseteq NP$，因为可让见证为空，直接判定。$NP$ 不等于“所有不是 P 的问题”，也不代表所有实例都困难。

### 5.2 补语言和 co-NP

对复杂性类 $\mathcal C$，令 $\mathrm{co}\mathcal C=\{L:\overline L\in\mathcal C\}$。$P,BPP,P/poly$ 对 complement 封闭：反转判定输出即可。对于 $L\in coNP$，其 NO 实例具有多项式长度的可高效验证证书；等价地，$\overline L\in NP$。

若 $\mathcal C\subseteq\mathcal D$，则 $\mathrm{co}\mathcal C\subseteq\mathrm{co}\mathcal D$，但对单个语言的包含关系取补会反向：$L\subseteq K\Rightarrow\overline K\subseteq\overline L$。

重要的未知关系：$P\stackrel{?}=NP$、$NP\stackrel{?}=coNP$。如果 $P=NP$，则 $P=NP=coNP$；但 $NP=coNP$ 是否推出 $P=NP$ 并不知道。

### 5.3 Karp reduction (many-one reduction)

定义 $L\le_m^p K$：存在 DPT 映射 $h$，对所有 $x$，

$$
x\in L\iff h(x)\in K.
$$

如果 $K$ 容易，则 $L$ 容易；$K$ 至少与 $L$ 一样难。用解 $K$ 的算法 $M_K$ 计算 $M_K(h(x))$ 即得 $L$ 的判定器。归约的方向和算法流为：

> 要解决 $L$ 的输入 $x$ → 计算 $h(x)$ → 调用 $K$ 的解法 → 得到 $L$ 的 YES/NO。

NP-hard：任意 $L\in NP$ 均归约至 $K$。NP-complete：同时 NP-hard 且 $K\in NP$。因此证明一个 NP-complete 问题属于 P，就证明 $P=NP$。

若把 Karp 归约作为判据，P 中每一个非平凡语言都是 P-complete：对于 $K\in P$ 且 $K\ne\varnothing,\{0,1\}^*$，固定 $y\in K,z\notin K$，对任意 $L\in P$ 先判定输入，再输出 $y$ 或 $z$。因此研究 P 内部层次通常选用更弱的归约（例如 log-space）。在通常的语言模型与确定性多项式时间归约下，BPP 是否有完全问题是开放的；Promise-BPP 的完整性讨论有不同定义。

### 5.4 Bounded Halting 是 NP-complete

定义带一元编码时间与见证上界的有界接受问题：

$$
BH=\{(x,\langle M\rangle,1^t,1^v):\exists w\in\{0,1\}^{\le v},
$$

$$
 M(x,w)\text{ 在 }t\text{ 步内接受}\}.
$$

证明：

- 属于 NP：见证 $w$ 长度不超过 $v$；通用机器检查编码，模拟 $M(x,w)$ 最多 $t$ 步并检查接受。因 $t,v$ 一元编码，验证时间对整个输入是多项式。
- NP-hard：对任意 $L\in NP$，固定验证器 $V$，令其 witness 长度界为 $p(n)$、运行时间界为 $q(n)$。构造 $x\mapsto(x,\langle V\rangle,1^{q(|x|)},1^{p(|x|)})$。当且仅当 $x\in L$ 时该实例属于 $BH$。

所以 $BH$ 是 NP-complete。Cook–Levin 定理则证明 SAT 是 NP-complete；直觉是将有限长度计算历史编码成布尔公式。

### 5.5 P 与 NP 间的困难层次

Ladner 定理：若 $P\ne NP$，则存在 $L\in NP\setminus P$ 且 $L$ 不是 NP-complete（针对多项式 many-one 归约）。称为 NP-intermediate。不能据此直接断言一个具体候选问题就是 NP-intermediate。

如果 $K$ NP-complete，$K\in P\iff P=NP$。整数分解的判定版本是一个可能的 NP-intermediate 候选，下一节证明它属于 $NP\cap coNP$ 的证明。

## 06. Factoring and Complexity-Theoretic OWF

### 6.1 FACTOR 的判定形式

定义（对 $N\ge2$）

$$
\mathrm{FACTOR}=\{(N,B):\exists d\mid N,\ 1<d\le B\}.
$$

整数用二进制编码，因此 $N$ 的输入长度约为 $\log_2N$。可用自定界编码区分二元组，例如先给第一串长度再连接两串，也可以使用逐位双写与分隔符的方式。

若 FACTOR 在 P，则可二分查找最小非平凡因子：先以 $[2,N]$ 为范围，在中点 $B$ 询问是否存在因子不大于 $B$，根据 YES/NO 收缩区间。经过 $O(\log N)$ 次调用得到最小因子，除去它后对商重复，最多进行 $O(\log N)$ 次分解，故整体为多项式时间。

FACTOR 属于 NP：证书为 $d$，检查 $1<d\le B$ 和 $d\mid N$。它也属于 co-NP：NO 实例证书为完整的质因数分解

$$
N=\prod_{i=1}^k p_i^{e_i},\qquad p_i>B\text{ for all }i.
$$

验证器检查指数为正、各 $p_i$ 为素数（例如用 AKS 确定性多项式时间素性测试）、乘积正确，并检查阈值。若任何因子不大于 $B$，则必有一个质因子不大于 $B$，NO 证书不可能通过。格式错误实例可以单独处理。

### 6.2 为什么分解不太可能 NP-complete？

若 $L$ 是 NP-complete 且 $L\in coNP$，则对任意 $K\in NP$，有 $K\le_m^p L$，取补仍有 $\overline K\le_m^p\overline L$。因 $\overline L\in NP$，而 NP 对 Karp 归约向下封闭，得 $\overline K\in NP$，即 $K\in coNP$。于是 $NP\subseteq coNP$；再取补得到相反包含，从而 $NP=coNP$。

因此在通常假设 $NP\ne coNP$ 下，FACTOR 不可能是 NP-complete。但这既不是它不在 P 的证明，也未证明其在密码学平均情形下困难。

### 6.3 Complexity-theoretic OWF

复杂性意义的 OWF 是比密码学 OWF 更弱的概念：$f$ 可在 DPT 中计算，却不存在一个 DPT 反演算法对每个 $n$ 及每个 $y\in f(\{0,1\}^n)$ 都成功找到长度 $n$ 的原像。这是最坏情形条件，而非随机输入上的安全性。

**定理：** 存在复杂性意义的 OWF 当且仅当 $P\ne NP$。其中反演器的输入为 $1^n,y$。

方向一：假设 $P=NP$。对任意多项式时间函数 $f$，定义前缀语言

$$
L_f=\{(1^n,y,z):\exists x\in\{0,1\}^n,\ f(x)=y,\ z\text{ 是 }x\text{ 的前缀}\}.
$$

显然属于 NP，见证 $x$。因 $P=NP$，该语言可在 DPT 内判定。反演器从空字符串 $z$ 开始，查询 $z0$ 能否补成原像；若 YES 则追加 0，否则追加 1（在合法像上至少一个可行）。经过 $n$ 次查询找出原像。故不存在这种 OWF。

方向二：假设不存在复杂性 OWF。对任何 $L\in NP$，令 $V(x,w)$ 为验证器、见证填充至规定长度 $p(|x|)$。构造可计算函数，使接受的 $(x,w)$ 映射至带标记的 $x$，拒绝的映射到统一失败标记 $\bot$。例如：

当 $V(x,w)=1$ 时定义 $f(x,w)=1\Vert x$；否则定义 $f(x,w)=0$。

给定 $x$，调用反演器寻找 $1\Vert x$ 的原像，检查返回的编码、$x$ 和 $w$。若 $x\in L$，一定成功；若 $x\notin L$，没有满足关系的原像，检查拒绝。可用固定长度、单射编码实现 $n$ 到 $(x,w)$ 的长度映射（含必要填充）。于是 $L\in P$，所以 $P=NP$。

同理，使用相应的最坏情形随机或 circuit 反演定义，可以讨论 $NP$ 与 BPP 或 $P/poly$ 的关系，必须明确错误率、长度与一致性要求。

### 6.4 密码学 OWF 与 NP 难度并非等价

$$
\text{Cryptographic OWF exists}\Longrightarrow P\ne NP.
$$

反向是开放问题：$P\ne NP$ 只保证存在最坏情形困难输入，不保证输入从均匀分布抽取时仍难。甚至在某些候选函数上，绝大多数输入都可能容易反演。

一个限制性论证：假设存在针对某个高效可计算单向置换 $f$ 的确定性黑盒归约 $R$，只要给它能够完美反演 $f$ 的预言机，就能决定 NP-complete 语言 $L$。用完美反演器 $f^{-1}$，反转 $R$ 的输出可决定 $\overline L$。把每次预言机回答 $a_i=f^{-1}(q_i)$ 作为 witness；验证器模拟 $R$ 并逐次检查 $f(a_i)=q_i$。由于 $f$ 是置换，每次回答唯一，验证不会接受伪造的 oracle 计算路径。于是 $\overline L\in NP$，推出 $NP=coNP$。

范围：这里使用确定性多项式归约、完美反演器和可验证且唯一的反演结果，不能扩大成“一切 NP-hardness 归约都不可能”。

## 07. Decision vs. Search and Hardcore Bits

### 7.1 Turing / Cook reduction

函数 $f$ 可 Turing 归约至语言 $L$，若存在多项式时间确定性预言机机器 $T$ 使得 $T^L(x)=f(x)$。它可以依赖前面的返回值自适应查询 $L$ 多次，而普通 Karp 归约只映射一次并保留 YES/NO。

若 $f=\chi_K$，写作 $K\le_T^p L$。

- Karp 归约必然给出 Turing 归约，反向一般不成立。
- 任意语言 $L$ 都 Turing 归约至 $\overline L$：查询一次并反转输出。
- 若 $K$ NP-complete，则每个 $L\in coNP$ 都 Turing 归约至 $K$；因为 $\overline L\in NP$，先 Karp 归约至 $K$，最后反转。
- NP 对 Karp 归约向下封闭；对一般 Turing 归约则不能作同样断言。否则由第三条可推出 $coNP\subseteq NP$。

### 7.2 从判定到搜索

对于具有多项式长度输出的函数 $f$，可定义语言 $\mathrm{Prefix}_f=\{(x,z):z\text{ 是 }f(x)\text{ 的前缀}\}$。查询当前前缀拼接 0 或 1，并检查是否已经结束，即可逐位构造输出。已知输出长度时最多为该长度的多项式次数查询。

对 NP 关系 $V(x,w)$，其 witness-prefix 语言也在 NP。给出这个判定预言机，就能搜索 witness。这解释了第六章为何 $P=NP$ 会消灭密码学 OWF。

### 7.3 RSA 的最低有效位（LSB）例子

RSA 置换（在合适密钥下）为 $f_{N,e}(x)=x^e\bmod N$，$N=pq$ 为奇数，$\gcd(e,\varphi(N))=1$。给定 $N,e,y=x^e\bmod N$，RSA 反演是找 $x$。

假设存在完美预测器 $P(N,e,y)=\mathrm{lsb}(x)$，展示如何用它反演。RSA 的乘法结构给出

$$
 f(2^i x\bmod N)=2^{ie}y\bmod N.
$$

对 $i=1$ 查询最低位：当 $x<N/2$ 时，$2x$ 未发生模回绕且为偶数；否则 $2x-N$ 为奇数。因此返回位告诉我们 $x$ 位于下半区还是上半区。接着查询 $4^ey,8^ey,\dots$ 对应密文，每次确定下一个二分区间。更精确地，$b_i=\mathrm{lsb}(2^ix\bmod N)=\lfloor 2^ix/N\rfloor\bmod 2$，即 $x/N$ 二进制展开中的第 $i$ 位。因为 $N$ 奇数，经过 $\lceil\log_2N\rceil+1$ 次查询，区间宽度小于 $1/N$，可恢复唯一整数 $x$。

严格 RSA LSB 定理还需要处理仅具有非可忽略优势的概率预测器，不是简单重复对同一输入投票就必然正确。上述推导是完美预测器情形的 decision-to-search 归约。

### 7.4 Hardcore predicate（硬核谓词）

对于多项式可计算函数 $f$，一个可在 DPT 计算的位函数 $h:\{0,1\}^*\to\{0,1\}$ 是 hardcore bit，如果所有 PPT 预测器都满足

$$
\Pr_{x\leftarrow U_n}[P(1^n,f(x))=h(x)]\le\tfrac12+\mathrm{negl}(n).
$$

其中概率也包含内部随机性。等价形式：

$$
(f(U_n),h(U_n))\approx_c(f(U_n),U_1),
$$

右侧均匀位独立于左侧的函数像。

证明两个方向：

1. 有预测器 $P$，定义 $D(y,b)=1$ 当且仅当 $P(y)=b$。真实分布下接受率为预测成功率，随机位时为 $1/2$，从而有同等区分优势。
2. 有二值区分器 $D$，随机猜位 $a$，调用 $D(y,a)$，若返回 1 则猜 $a$，否则猜 $1-a$。设真实位与翻转位的接受概率分别为 $p_1,p_0$。预测成功率 $1/2+(p_1-p_0)/2$；区分器在真实与独立随机位下接受率之差也是 $(p_1-p_0)/2$。若方向为负，反转输出即可（非统一模型或选好固定符号的子序列）。

并非任意输入位都是硬核位：若 $f$ 为 OWF，令 $f'(x)=f(x)\Vert\mathrm{lsb}(x)$。猜测一个位可将 $f'$ 的反演器变成 $f$ 的反演器，成功率损失至多因子 2，因此 $f'$ 仍是 OWF，但最低位已直接公开。

## 08. Goldreich-Levin Theorem

### 8.1 构造与定理

对于任意 OWF $f$，令 $r\leftarrow U_n$，扩展函数 $F(x,r)=(f(x),r)$。定义模 2 内积

$$
h(x,r)=\langle x,r\rangle=\bigoplus_{j=1}^n x_jr_j.
$$

**Goldreich–Levin 定理（GL, 1989）：** 若 $f$ 单向，则上述 $h$ 是 $F$ 的硬核谓词。因此 $(f(x),r,\langle x,r\rangle)\approx_c(f(x),r,U_1)$。注意随机掩码 $r$ 是公开的；只隐藏 $x$。

若存在完美预测器，则可用标准基 $e_i$ 直接询问 $\langle x,e_i\rangle=x_i$。另一种方法使用随机矩阵：独立选 $n$ 个随机向量 $r_i$，获得 $y_i=\langle x,r_i\rangle$，建立 $\mathbb F_2$ 上的线性方程 $Rx=y$。矩阵满秩概率为

$$
\Pr[\mathrm{rank}(R)=n]=\prod_{j=0}^{n-1}(1-2^{j-n}),
$$

趋近于约 0.2888，可用重复选取或额外行来提升概率。但实际预测器仅略好于随机猜测，不能直接相信每个方程。下面处理带噪声的情况。

### 8.2 Splitting Lemma 与两两独立

**分裂引理（Splitting Lemma）：** 令 $X,Z$ 独立，概率算法 $P$ 的全局成功率为 $\alpha$。定义 $x$ 为 $\beta$-good，如果固定该 $x$ 时对 $Z$ 和内部随机性成功率至少 $\beta$。令 $g=\Pr[X\text{ is good}]$。则

$$
\alpha\le g+(1-g)\beta,\qquad g\ge\frac{\alpha-\beta}{1-\beta}\ge\alpha-\beta.
$$

特别地，若预测的总体成功率为 $1/2+\varepsilon$，取 $\beta=1/2+\varepsilon/2$，至少 $\varepsilon/2$ 的 $x$ 具有不小于 $\varepsilon/2$ 的条件优势。对非单射 $f$，这里必须按原输入 $x$ 条件化，因为真实内积依赖 $x$，而非仅依赖 $f(x)$。

**两两独立（pairwise independence）** 是任意两变量独立，不要求全部联合独立。例如独立均匀 $a,b\in\mathbb F_2^n$，三者 $a,b,a\oplus b$ 两两独立，却满足确定性关系。

Chebyshev 不等式：若 $X_1,\ldots,X_m$ 两两独立、同均值 $\mu$、方差 $\sigma^2$，则平均值的方差为 $\sigma^2/m$，故

$$
\Pr\left[\left|\frac1m\sum X_j-\mu\right|\ge t\right]\le\frac{\sigma^2}{mt^2}.
$$

Bernoulli 变量方差不超过 $1/4$。对两两独立随机变量不能直接使用要求完全独立的经典 Chernoff，但 Chebyshev 足够进行 GL 多数投票。

### 8.3 构造反演器（带噪声预测）

反设 PPT 预测器 $P$ 满足

$$
\Pr[P(1^n,f(x),r)=\langle x,r\rangle]\ge\tfrac12+\varepsilon(n),
$$

其中对无穷多个 $n$ 有 $\varepsilon(n)\ge1/p(n)$，$p$ 为多项式。给定 $y=f(x)$，构造反演器（使用已知的逆多项式优势下界 $\eta=1/p(n)$）：

1. 选择 $L=O(\log(n/\eta))$，使 $M=2^L-1\ge 16n/\eta^2$。
2. 随机采样 $s_1,\ldots,s_L\leftarrow U_n$，随机猜测 $b_j\in\{0,1\}$，作为 $\langle x,s_j\rangle$ 的猜测。
3. 对每个非空子集 $J\subseteq\{1,\ldots,L\}$，计算 $s_J=\bigoplus_{j\in J}s_j$、$b_J=\bigoplus_{j\in J}b_j$。当所有基本猜测正确时，$b_J=\langle x,s_J\rangle$。
4. 对每个坐标 $i$，用独立随机性查询 $P(y,s_J\oplus e_i)$，将返回位与 $b_J$ 异或，得到对 $x_i$ 的候选预测。对全部 $J$ 的候选做多数投票得到 $x_i'$。
5. 拼出 $x'$，检查 $f(x')=y$，若相等返回 $x'$。

关键恒等式：

$$
\langle x,s_J\oplus e_i\rangle\oplus b_J=\langle x,e_i\rangle=x_i.
$$

非空子集的向量 $s_J$ 各自均匀，不同非空子集对应的两个向量两两独立；这是因为两个不同的非零系数向量在 $\mathbb F_2$ 线性独立，其线性组合映射具有满秩。异或固定 $e_i$ 不改变独立性。

### 8.4 成功概率与运行时间

令 $x$ 为 good，固定其条件优势至少 $\eta/2$。考虑每个坐标的错误指示变量 $E_{i,J}$。在所有 $b_j$ 猜对条件下，随机 $s_j$ 的分布不变（每组向量猜全对概率恒为 $2^{-L}$）。因此每个错误变量的均值至多 $1/2-\eta/2$，且两两独立。

多数票出错需要平均错误率偏离均值至少 $\eta/2$。Chebyshev 给出

$$
\Pr[x_i'\ne x_i\mid x\text{ good, guesses correct}]\le\frac{1}{M\eta^2}.
$$

再由 union bound，任意一个坐标错误的概率不超过 $n/(M\eta^2)\le1/16$。反演总成功概率至少

$$
\frac{\eta}{2}\cdot2^{-L}\cdot\frac{15}{16},
$$

因为 good 输入、正确猜中基础内积及所有多数投票正确三个条件依次成立。所需查询数 $nM$ 为多项式，$2^{-L}=1/\mathrm{poly}(n)$，所以成功率非可忽略，这与 $f$ 单向矛盾。

**为何证明有价值？** OWF 只要求整个原像无法高效恢复，不排除许多位都被泄露；GL 保证至少可以构造一种难以预测的位，为从 OWF 构造伪随机性提供桥梁。

## 09. Minicrypt, PRG and PRF

### 9.1 Minicrypt 的含义

Impagliazzo 的思想实验将密码学能力分层。Minicrypt 是 OWF 存在、但公共通信下的密钥交换等更强能力不存在的假想世界。在 OWF 存在的条件下，可构造 PRG、PRF、MAC、对称加密和数字签名等。

不能把“目前不能通过某种黑盒归约从 OWF 构造 KE”直接写成“OWF 在现实中绝不蕴含 KE”。黑盒分离限制的是特定构造与证明机制。碰撞抗性散列（CRHF）、公钥加密和 KE 不能简单从 OWF 的存在性或 PRG 的定义直接得出。

### 9.2 PRG 的定义

伪随机生成器（pseudorandom generator）是确定性多项式时间函数

$$
G:\{0,1\}^n\to\{0,1\}^{\ell(n)},\qquad \ell(n)>n,
$$

满足 $G(U_n)\approx_c U_{\ell(n)}$。三个要求：确定性可计算、长度扩张、计算不可区分。

从信息论角度，$|\mathrm{Im}(G)|\le2^n$，故

$$
\Delta(G(U_n),U_{\ell(n)})\ge1-2^{n-\ell(n)}.
$$

如果输出扩张为 $2n$，统计距离至少 $1-2^{-n}$，几乎最大，但 PPT 仍可能无法识别值域。这正是统计安全与计算安全的分界。

### 9.3 从单向置换到 PRG

设 $f_n:\{0,1\}^n\to\{0,1\}^n$ 为单向置换，$h$ 为其硬核位。定义 $G(x)=f(x)\Vert h(x)$。由硬核位安全性，

$$
f(U_n)\Vert h(U_n)\approx_c f(U_n)\Vert U_1\stackrel{d}{=}U_{n+1}.
$$

最后一步依赖置换保持均匀性。若 $f$ 是一般 OWF，其输出不一定均匀，不能直接套用此构造。用 GL 对单向置换的扩展 $F(x,r)=(f(x),r)$ 仍为置换，因此可获得硬核位。

**一般存在性定理（HILL）：** 任何密码学 OWF 均蕴含 PRG 的存在（Håstad、Impagliazzo、Levin、Luby）。其一般构造远比此置换例子复杂。

### 9.4 扩张到任意多项式长度

若一个 PRG $G:\{0,1\}^n\to\{0,1\}^{n+1}$，写成 $G(s)=S(s)\Vert B(s)$，前 $n$ 位为下一状态，最后一位为输出。初始 $s_0\leftarrow U_n$，反复计算

$$
s_i\Vert b_i=G(s_{i-1}),\quad i=1,\ldots,t(n).
$$

返回 $b_1\Vert\cdots\Vert b_t$，也可返回最终状态连同所有输出位。取多项式且 $t(n)>n$ 即得到扩张生成器。

证明：构造 $H_i$，将前 $i$ 个输出位与此时状态替换为独立均匀位串，再从均匀状态继续迭代。$H_0$ 是真实序列，$H_t$ 是均匀序列，每一跳对应 $G(U_n)$ 与 $U_{n+1}$ 的区分挑战。应用 Hybrid Argument 得结论。

反方向 PRG 推出 OWF：先将输出扩张到 $2n$，令 $f(x)=G(x)$。如 $A$ 能反演，区分器收到 $y$ 后执行 $x'\leftarrow A(y)$ 并检查 $G(x')=y$。真实世界接受率等于反演成功率，均匀世界接受率至多 $2^{-n}$。故 $G$ 的单向性成立。

### 9.5 PRF 的定义与随机函数

伪随机函数（pseudorandom function）是带密钥的高效确定性函数族

$$
F_k:\{0,1\}^{i(n)}\to\{0,1\}^{o(n)},\quad k\leftarrow U_n.
$$

敌手可自适应查询函数接口，区分真实的 $F_k$ 与完全随机函数 $R$。后一种是在函数集合中均匀选函数，对于不同输入独立均匀选输出，相同输入返回相同结果。

$$
\mathrm{Adv}^{D}_{F}(n)=|\Pr[D^{F_k}(1^n)=1]-\Pr[D^R(1^n)=1]|.
$$

所有从 $i$ 位串到 $o$ 位串的函数数量为 $(2^o)^{2^i}=2^{o2^i}$。PRF 只需 $n$ 位密钥；真实随机函数可能需要指数级表格。模拟随机函数时，可 lazy sampling：首次查询 $x$ 时抽取 $R(x)$ 并缓存，之后重复查询返回同值。

区别：PRG 输出一个多项式长度的随机状字符串；PRF 提供一个可能具有指数大小定义域、却可高效按需计算的随机状函数。

### 9.6 GGM 构造（Goldreich–Goldwasser–Micali）

使用长度加倍 PRG $G(s)=G_0(s)\Vert G_1(s)$，每部分 $n$ 位。根节点标签为密钥 $k$。对输入 $x=x_1\cdots x_n$，逐位从根向下：

$$
s_0=k,\qquad s_i=G_{x_i}(s_{i-1}),\qquad F_k(x)=s_n.
$$

例如 $x=010$，对应根向左、向右、向左三步：$G_0(G_1(G_0(k)))$。同一前缀的多个查询共享上层节点。每次计算最多 $n$ 次 PRG，不需要构建完整二叉树。

安全证明思路：定义按树深度或按访问节点的 hybrids。$H_0$ 是真实 GGM 树，最终 hybrid 使叶标签成为独立均匀串，即随机函数。若一个区分器只发出 $q(n)$ 个查询，在每层最多访问 $q(n)$ 个节点，共 $O(nq(n))$ 个相关节点。按需生成节点并缓存，逐一用独立随机串替换某节点的两子节点标签。每次替换对应一次 PRG 挑战，混合损失为多项式。不能直接替换完整指数级树并声称混合损失仍是多项式。

PRF 到 PRG：在通常输入输出长均为 $n$ 的设定中，定义 $G(k)=F_k(0^n)\Vert F_k(1^n)$。区分器可查询两个不同点。在真实随机函数世界，这两个返回值独立均匀，于是 PRG 成立。若定义域、值域过小则不一定长度扩张，例如一位输入和一位输出的函数可用两个随机位完整描述，并不蕴含非平凡生成器。

### 9.7 PRF 到 MAC / 对称加密

MAC（message authentication code）：$\mathrm{Tag}_k(m)=F_k(m)$，验证重新计算并比较。对固定长度消息，随机函数在未查询消息上输出均匀 $n$ 位标签，伪造成功概率为 $2^{-n}$，再由 PRF 安全性转化。可变长消息需要合适编码或 MAC 构造。

随机化对称加密：取新鲜 nonce $r\leftarrow U_n$，输出 $(r,F_k(r)\oplus m)$。在 PRF 被随机函数替换且 nonce 不碰撞时，消息掩码独立均匀，故 IND-CPA 安全。多项式次随机 nonce 的碰撞概率可用 birthday bound 控制。此式只保密、不提供完整性，不是 AEAD。

## 10. Digital Signatures and CAP Reductions

### 10.1 数字签名与 EUF-CMA

签名方案 $\mathcal S=(\mathrm{KGen},\mathrm{Sign},\mathrm{Verify})$。密钥生成输出 $(sk,vk)$；签名以 $sk,m$ 为输入输出 $\sigma$；验证以 $vk,m,\sigma$ 为输入输出 0/1。完全正确性：

$$
\Pr[\mathrm{Verify}(vk,m,\mathrm{Sign}(sk,m))=1]=1.
$$

EUF-CMA（existential unforgeability under chosen-message attacks）实验：

1. 挑选密钥对，把验证密钥 $vk$ 交给 PPT 敌手 $A$。
2. $A$ 自适应查询签名 oracle，获得所选消息签名。
3. $A$ 输出 $(m^*,\sigma^*)$，若验证通过且 $m^*$ 从未向签名 oracle 查询，则获胜。

安全：每个 PPT 敌手的获胜概率 negligible。Key-only attack 不允许任何签名查询；one-time security 允许至多一次查询。Strong unforgeability 还禁止对已查询消息产生一个此前未返回的新签名，属于更强定义。

### 10.2 签名推出 OWF

固定 KeyGen 的随机输入长度，将其确定化，定义 $f(r)=vk$，其中 $(sk,vk)=\mathrm{KGen}(1^n;r)$。若 $A$ 能反演 $f$ 得到 $r'$，则用相同 KeyGen 计算与 $vk$ 对应的 $sk'$，随后对任选消息签名。正确性确保签名验证通过，直接破坏 key-only security。因此安全的签名推出 OWF（函数族编码与前面相同）。

### 10.3 Lamport One-Time Signature

给定 OWF $f$，签名消息 $m\in\{0,1\}^n$。对每个位置 $i$ 随机选取两份秘密原像 $x_{i,0},x_{i,1}\leftarrow U_n$。公钥为 $y_{i,b}=f(x_{i,b})$，私钥为所有 $x_{i,b}$。

| 操作 | 内容 |
|:--|:--|
| KeyGen | 生成 $2n$ 个秘密值及其函数像 |
| Sign | 对每个 $i$ 公布 $x_{i,m_i}$ |
| Verify | 验证每个 $f(\sigma_i)=y_{i,m_i}$ |

一个简短示例：消息 010 时，签名公开 $(x_{1,0},x_{2,1},x_{3,0})$；如果伪造消息 011，攻击者必须为第三个位置提供 $y_{3,1}$ 的原像，之前没有获得对应秘密。

**归约证明。** 给定单向性挑战 $y=f(x)$，归约 $R$ 随机选择位置 $j\in\{1,\ldots,n\}$ 与位 $a\in\{0,1\}$，将 $y_{j,a}$ 替换成挑战 $y$，其余公钥按正常生成。敌手选择签名消息 $m$，若 $m_j=a$，因无法生成挑战原像，归约中止；否则可模拟完整签名。敌手若输出合法不同消息 $m^*$，至少一个位置不同。当 $m_j\ne a$ 且 $m_j^*=a$ 时，$\sigma_j^*$ 即挑战原像。

位置与位在真实实验隐藏，故可用与真实实验耦合的概率：

$$
\Pr[R\text{ inverts}]\ge\frac{\Pr[A\text{ forges}]}{2n}.
$$

推导中不需要假设“成功伪造”和“不 abort”独立；先固定真实实验的成功 transcript，再随机挑选一个变化位置和对应位，至少有一个好选择。以非可忽略伪造概率推出非可忽略反演概率，矛盾。

多次使用同一套 Lamport 密钥可能逐步公开两个候选秘密，导致可拼接伪造。一般多次签名方案需进一步构造（不是简单重复使用 OTS 私钥）。

### 10.4 安全归约的形式与方向

假设原语 $Q$（底层难题）安全，要构造原语 $P$。构造记作 $C^f$，$f$ 是底层实例，目标安全性证明将能够攻击 $C^f$ 的敌手 $A$ 转化为破解 $f$ 的算法 $R^{A,f}$。

> 构造方向：$Q$ → $P$；安全归约方向：攻破 $P$ → 攻破 $Q$。

典型证明给出时间与优势关系，例如

$$
\mathrm{Adv}_Q(R^A)\ge \mathrm{Adv}_P(A)/\mathrm{poly}(n)-\mathrm{negl}(n).
$$

若 $A$ 是 PPT 且有非可忽略优势，$R^A$ 必须也是 PPT 且有非可忽略优势，才足以进行反证。注意量化：基础单向函数、构造、归约和敌手是否统一选择、是否依赖具体代码，决定归约的类别。

### 10.5 CAP notation（三维黑盒分类）

Baecher–Brzuska–Fischlin (2013) 的 CAP 框架扩展了 Reingold–Trevisan–Vadhan (RTV, 2004)。三个位置分别表示：

| 位 | B = black-box | N = non-black-box |
|:--|:--|:--|
| C | 构造仅通过底层 primitive 接口使用它 | 构造可依赖具体 primitive |
| A | 归约对 adversary 使用统一黑盒算法 | 归约可依赖具体 adversary |
| P | 归约对 primitive 使用统一黑盒算法 | 归约可依赖具体 primitive |

把原语抽象为 $Q=(\mathcal F_Q,\mathcal R_Q)$：$\mathcal F_Q$ 是所有满足功能的实例，$\mathcal R_Q$ 是定义成功攻击的关系；若 $(f,A^f)\in\mathcal R_Q$，表示 $A^f$ 能攻破 $f$。对 $P$ 同理。$C^f\in\mathcal F_P$ 是功能正确性。

以 $P\leadsto Q$ 表示安全归约从 P 到 Q。Fully black-box (BBB) 的示意性定义：

$$
\exists C\ \exists R\ \forall f\ \forall A:\quad
$$

$$
(C^f,A^f)\in\mathcal R_P\Rightarrow(f,R^{A,f})\in\mathcal R_Q.
$$

其中 $C,R$ 为适当的 PPT oracle 算法，且 $C^f$ 功能正确。若原语或敌手必须高效，应额外注明相应限制；完全黑盒范式可量化包括无界 oracle 在内的更大类对象。

| 类型 | 典型量词顺序（省略 PPT 和功能关系） |
|:--|:--|
| BBB | $\exists C\exists R\forall f\forall A$ |
| BBN | $\exists C\forall f\exists R\forall A$ |
| BNB | $\exists C\forall A\exists R\forall f$ |
| BNN | $\exists C\forall A\forall f\exists R$ |
| NBB | $\exists R\forall f\exists C\forall A$ |
| NBN | $\forall f\exists C\exists R\forall A$，R 可依赖 f |
| NNN | $\forall f\exists C\forall A\exists R$ |

说明：NBB 中的 $R$ 必须在选择 $f$ 之前确定，因此与 NBN 不同；后一种允许 $R$ 依赖于 $f$。NNB 的要求在论文的自然模型中无法同时给出有意义的依赖顺序：$C$ 依赖 $f$，$R$ 依赖 $A$，却必须独立于 $f$，需特殊处理，不在此表中作为通用标准类型。

B 比 N 要求更强，因而 BBB 可以推出放宽对应坐标后的类型（反向一般不成立）。Lamport OTS 的证明是典型 BBB；GL 证明需要知道敌手成功优势的多项式下界来设置重复次数，因此它是参数依赖归约的典型例子，严格分类中可呈现为 BNB。论文区分 parameter-aware 与真正读取敌手代码的用法；不要误以为依赖一个数值参数必然需要读取程序内部。

## 11. Meta-Reductions and Schnorr Signatures

### 11.1 Meta-reduction 的逻辑

普通归约：假设存在能破坏方案 $P$ 的敌手 $A$，归约 $R^A$ 破解困难原语 $Q$。Meta-reduction 是对这个归约本身做归约：假设某类 $R$ 存在，构造 $M^R$ 求解一个被假设困难的问题 $Q'$。

- $R$ 认为自己正在与能成功攻击 $P$ 的黑盒 $A$ 互动。
- $M$ 负责高效模拟 $A$ 的接口行为，同时嵌入自己的 $Q'$ 挑战。
- $R$ 输出底层问题答案后，$M$ 利用该答案解决 $Q'$。
- 若 $Q'$ 被假设困难，且 $M$ 高效成功，则该类 $R$ 不可能存在。

在典型证明中，真正的 $A$ 可以无界，但 $M$ 必须能利用自己游戏的资源高效模拟 $A$ 对 $R$ 的输出。这是黑盒限制的核心。若原定理只量化 PPT 敌手，则不能直接用无界 $A$ 触发它。

### 11.2 Schnorr identification 和特殊可靠性

设 $\mathbb G=\langle g\rangle$ 为素数阶 $q$ 的循环群，私钥 $x\in\mathbb Z_q$，公钥 $X=g^x$。三步识别协议：

| 步骤 | Prover | Verifier |
|:--|:--|:--|
| Commit | 随机 $r\leftarrow\mathbb Z_q$，发送 $R=g^r$ | 接收 R |
| Challenge | 接收 $c$ | 均匀取 $c\leftarrow\mathbb Z_q$ 并发送 |
| Response | 返回 $z=r+cx\bmod q$ | 检查 $g^z=RX^c$ |

正确性：$g^{r+cx}=g^r(g^x)^c=RX^c$。

Special soundness：若获得同一承诺 $R$ 下两个接受 transcript $(R,c,z),(R,c',z')$ 且 $c\ne c'$，则

$$
g^{z-z'}=X^{c-c'},\qquad x=(z-z')(c-c')^{-1}\bmod q.
$$

由于 $q$ 为素数且挑战不同，模逆存在。**Honest-verifier zero knowledge：**先随机选 $c,z$，计算 $R=g^zX^{-c}$，即可生成与真实诚实验证者 transcript 同分布的模拟结果。

### 11.3 Fiat–Shamir：从交互识别到数字签名

把挑战改为散列 $c=H(R,m)$（现代方案通常还将公钥和域分隔等纳入输入）。签名输出 $\sigma=(R,z)$，验证重新计算 $c$ 并检查 $g^z=RX^c$。

在 Random Oracle Model (ROM) 中，散列被视为理想公开随机函数，归约可在适当证明中模拟、重编程 oracle，并利用分叉（forking）获得同一 $R$ 的不同挑战，从而提取 DL。标准模型中，$H$ 是公开确定的高效函数，实现不能由归约随意改变某一输入上的值。因此 ROM 中的证明技术不能未经证明地直接搬到标准模型。

### 11.4 One-More Discrete Logarithm（OMDL）

游戏有两类 oracle：

- Challenge oracle：每次提供新的均匀群元素 $R_i$。
- DL oracle：输入任意群元素 $Y$，返回 $\log_g Y$。

敌手获得 $s+1$ 个挑战（或更多），只能调用 DL oracle 至多 $s$ 次，却必须输出所有挑战的正确离散对数。OMDL 假设要求 PPT 敌手成功率可忽略。它不同于普通 DL：敌手允许向求对数 oracle 请求帮助，但必须“多解一个”。

### 11.5 关于 Schnorr 签名的代数 Meta-reduction

**限制性定理。**若 OMDL 假设成立，则在标准模型中，不存在相应的代数、敌手黑盒式归约，将 Schnorr 的通用 key-only 伪造者变成 DL 求解器（属于所讨论的代数 NBN 型归约）。更精确的结果涉及 universal forger、代数归约及对重绕、随机带的一致性约束；这不是针对所有标准模型安全证明的无条件不可能性。

设归约想求 $X=g^x$ 的离散对数。它向伪造者提交的公钥必须有已知代数表示

$$
X_i=g^{a_i}X^{b_i},\quad a_i,b_i\in\mathbb Z_q.
$$

伪造者可以是无界的：它选消息 $m_i$ 和随机承诺 $R_i$，计算 $c_i=H_i(R_i,m_i)$，再对 $Y_i=R_i X_i^{c_i}$ 穷举求对数 $z_i=\log_gY_i$，输出合法签名 $(R_i,z_i)$。通过适当的随机带定义与缓存，可以保持重复调用时的行为一致。

假设归约 $R$ 能利用该伪造者输出 $x$。Meta-reduction $M$ 如下模拟：

1. 从 OMDL 的挑战 oracle 取得 $X=R_0$，交给假设的 DL 归约。
2. 对归约发起的每个需要新的伪造者实例，取 OMDL challenge $R_i$，选消息 $m_i$，计算 $c_i=H_i(R_i,m_i)$。
3. 调用 DL oracle 对 $Y_i=R_i X_i^{c_i}$ 求对数得到 $z_i$；将 $(m_i,(R_i,z_i))$ 返回给归约。它是有效签名。
4. 若归约输出 $x=\log_g X$，利用已知 $a_i,b_i,c_i,z_i$ 计算

$$
\log_g R_i=z_i-c_i(a_i+b_i x)\pmod q.
$$

每次伪造模拟只耗费一个 DL oracle 调用，却多获得一项挑战 $R_0=X$。若有 $s$ 个新伪造，共 $s$ 次 DL 查询，最后得到 $s+1$ 个挑战的离散对数，与 OMDL 假设矛盾。

需要强调：实际论文必须处理同一敌手随机带多次使用、challenge 查询相关性、hash 描述、代数表示的提取及查询预算。

## 12. Relativizing Reductions and Key Exchange

### 12.1 Relativizing reduction

相对化（relativization）指在所有相关算法都能访问统一预言机 $\Pi$ 的世界中讨论安全性。若存在 PPT oracle 实现 $I$ 使 $I^\Pi=f\in\mathcal F_Q$，且不存在能够访问 $\Pi$ 的 PPT 敌手破坏 $f$，则称 $Q$ 相对于 $\Pi$ 存在。

$P\leadsto Q$ 的 relativizing reduction 意味着：

$$
\forall \Pi:\quad Q\text{ exists relative to }\Pi\ \Rightarrow\ P\text{ exists relative to }\Pi.
$$

因此只要构造一个 oracle 世界，使 $Q$ 仍然安全而 $P$ 不可能安全，即可排除相对化归约，称 oracle separation。

### 12.2 NNN reduction 蕴含 relativizing reduction

在广义原语与攻击关系模型下，假设存在 NNN 归约。对一个 oracle $\Pi$，假设 $Q$ 存在相对实现 $f=I^\Pi$。NNN 允许对该 $f$ 选择一个具体构造 $C$，且对于每个攻击者有一台合适的归约 $R$。

若 $P$ 相对 $\Pi$ 不存在，则 $C^f$ 的实现 $C^{I^\Pi}$ 一定有一个 PPT $\Pi$-oracle 敌手 $A^\Pi$ 能破解。NNN 性质给出 $R^{A^\Pi,f}$ 能破解 $f$。由于 $f=I^\Pi$ 并且 $A$ 可以由 $\Pi$ 模拟，整个归约可视作一台 PPT $\Pi$-oracle 算法 $S^\Pi$，违反 $Q$ 在该世界中的安全性。

这要求原语、构造、攻击关系在所讨论的 oracle 世界中具有相应的统一意义，并且 NNN 量化允许相关 oracle 敌手；只在现实高效代码上作的归约未必自动相对化。结论有助于理解 oracle separation 比单纯排除 BBB 更强的模型范围。

### 12.3 Key Exchange 的正确性与弱安全

Alice 与 Bob 都是 PPT，独立采样随机带 $r_A,r_B$，通过公共信道交换消息 $m_1,\ldots,m_t$，最终输出 $k_A,k_B$。公开 transcript 记作 $\tau$。在任意固定随机带下，每次发送的消息只由本方随机带、公共参数与先前接收消息决定。

**完美正确：** 所有可产生的 transcript 与随机带组合，均有 $k_A=k_B$。

**弱安全定义（key recovery）：**对每个 PPT 被动窃听者 $E$，

$$
\Pr[E(1^n,\tau)=k_A]\le\mathrm{negl}(n).
$$

标准更强定义要求真实会话密钥与同长度独立均匀随机串计算不可区分，即 key indistinguishability。恢复困难不一定意味着输出看似均匀。未认证 KE 只考虑被动监听，不保证中间人攻击下通信双方身份。

**从 IND-CPA 公钥加密构造 KE。** Alice 生成公私钥对 $(pk,sk)$ 并发送 $pk$；Bob 均匀随机选 $k$，发送 $c=\mathrm{Enc}(pk,k)$；Alice 解密得到 $k$。完全正确性来自加密，密钥不可区分性可由 IND-CPA 归约得到（对均匀独立候选密钥挑战）。反过来，若已排除某类从 OWF 到 KE 的通用归约，也可借这一转换排除相应的 OWF 到 PKE 构造。

### 12.4 P=NP 时不存在完美正确、弱安全 KE

考虑语言

$$
\mathrm{ALICE}=\{(1^n,\tau):\exists r'_A,\ A(1^n;r'_A)\text{ 与 }\tau\text{ 一致}\}.
$$

一致性指重放 transcript 中收到的消息后，Alice 每个发送消息都与 $\tau$ 匹配。给出 $r'_A$ 后可高效验证，故语言属于 NP。若 $P=NP$，可用见证前缀搜索在多项式时间找到任一合法 $r'_A$。

让窃听者用 $r'_A$ 和 $\tau$ 重放 Alice，取得输出 $k'_A$。由于真实 Bob 的随机带 $r_B$ 与 $\tau$ 一致，而替代 Alice 也与 $\tau$ 一致，二者真实运行会生成相同 transcript。完美正确性保证新 Alice 的输出仍等于 Bob 的原输出 $k_B$，故 $k'_A=k_A$。窃听器可确定恢复密钥，破坏弱安全性。

因此弱安全、完美正确的 KE 存在蕴含 $P\ne NP$。接下来的问题是在拥有 random oracle 的世界里能否得到 KE。注意不能直接说 $P=NP$ 蕴含 $P^{RO}=NP^{RO}$。

### 12.5 Merkle Puzzles

Merkle 谜题是展示诚实方与敌手可能具有二次工作量差异的早期密钥交换思想。

取谜题难度 $\ell$，令 $M=2^\ell$。Alice 生成 $M$ 个谜题，每题隐藏独立随机标识 $id_i$ 与密钥 $k_i$。用 $\ell$ 位谜题秘密 $s_i$，由 random oracle（此处取支持足够长输出的随机函数族）得到足够长度的掩码。构造如下

$$
P_i=RO(s_i)\oplus(0^n\Vert id_i\Vert k_i).
$$

使用长零前缀作为解密正确性检查。Bob 随机选一个谜题，枚举 $M$ 个可能的秘密来解开它，取得标识和密钥，发送标识给 Alice；Alice 查询对应表格取得同一密钥。为避免相同谜题秘密导致掩码复用及信息泄露，严谨化可选独立且不复用的 oracle 输入（比如给每个谜题加公开唯一 salt），并确保标识独立且唯一。

- Alice 生成 $M$ 个谜题，工作量 $O(M)$（忽略多项式长度运算）。
- Bob 解一个谜题，平均穷举约 $M/2$ 次，工作量 $O(M)$。
- 朴素窃听者知道标识却不知道它对应哪题，平均需解约 $M/2$ 个谜题，每题约 $M/2$ 次查询，工作量约 $M^2/4$。严谨安全论证需要 oracle 查询下界，该式给出朴素攻击的直观工作量。
- 错误候选恰好产生长零前缀的概率为 $2^{-n}$，一次求解至多 $M$ 次尝试，误接受概率至多 $M2^{-n}$。

若令 $M$ 是 $n$ 的多项式以保证诚实双方高效，则 $M^2$ 也是多项式，不能抵抗所有 PPT 敌手。因此二次优势不等于标准渐近密码学安全，并不与下一章的不可构造结论冲突。

## 13. Random Oracles and One-Wayness

### 13.1 Random oracle 的定义

随机预言机为一族独立随机函数 $RO_n:\{0,1\}^n\to\{0,1\}^n$（输出长度也可依定义变化），对同一输入始终返回相同的值。所有参与者共享它，可以公开查询。它不是每次查询返回 fresh random bits 的随机数发生器。

安全性首先按选择 $RO$、随机输入 $x$ 和敌手随机性求平均。要证明某个固定 oracle 世界内的安全性，还需要交换量词，把“对每个敌手，随机 oracle 下平均困难”加强为“存在一个固定 oracle 对所有 PPT 敌手困难”。

### 13.2 随机函数的单向性查询界

给定 $y=RO(x)$，$x\leftarrow U_n$。任意算法 $A$ 可进行至多 $q(n)$ 次 oracle 查询，目标返回满足 $RO(x')=y$ 的任意 $n$ 位 $x'$。即使 $A$ 的内部计算时间无界，只要查询数有限，仍有

$$
\Pr[A^{RO}(1^n,RO(x))\text{ inverts}]\le 2(q(n)+1)2^{-n}.
$$

证明（可将最终输出加入查询列表，增加至多一项；重复查询不提供新信息）：

1. 若 $A$ 在某个查询点 $x_i\ne x$ 找到另一原像，其新的 oracle 输出是独立均匀 $n$ 位串。在尚未命中目标的适当条件下，碰到 $y$ 的概率为 $2^{-n}$。并集界贡献不超过 $(q+1)2^{-n}$。
2. 查询到原始 $x$ 的概率也不超过 $(q+1)/2^n$。对已查询且均非 $x$ 的条件，$x$ 在剩余未查询点中保持均匀：第 $i$ 个不同查询命中它的条件概率为 $1/(2^n-i+1)$。前 $i-1$ 次未命中概率为 $(2^n-i+1)/2^n$，相乘给出第 $i$ 次首次命中概率 $2^{-n}$。

将两类情况相加，得到界。对多项式 $q(n)$，该界 negligible。若某些 oracle 查询输入长度不同，它们的输出对目标长度的隐蔽输入不提供相关信息；可以按首次访问目标长度的查询计数。

### 13.3 Markov inequality

对于非负随机变量 $Z$，任意 $t>0$：

$$
\Pr[Z\ge t]\le\frac{\mathbb E[Z]}{t}.
$$

应用一：期望 PPT 算法的截断。如果一个算法平均运行时间不超过 $q(n)$，成功率至少 $1/p(n)$，令截断时间 $T=2p(n)q(n)$，则超时概率至多 $1/(2p(n))$。截断后的严格 PPT 算法仍有至少 $1/(2p(n))$ 的成功率（在相同成功率条件所成立的参数上）。这是从 expected polynomial time 转到 strict PPT 的标准方法，须有已知或存在相应多项式界。

应用二：下面用它将 oracle 平均成功率转化为“几乎每个 oracle 上的成功率”。

### 13.4 Borel–Cantelli lemma 与固定 oracle

第一 Borel–Cantelli 引理：若一系列事件 $E_1,E_2,\ldots$ 满足

$$
\sum_{n=1}^{\infty}\Pr[E_n]<\infty,
$$

则 $\Pr[E_n\text{ infinitely often}]=0$。证明：对任意 $N$，无限多次发生意味着在 $N$ 之后至少发生一次，故概率不超过尾和 $\sum_{n\ge N}\Pr[E_n]$，令 $N\to\infty$ 即为零。不要求事件独立。

固定某个 PPT oracle 反演器 $A$，定义对于一个已经固定的随机函数族 $R$ 的成功率

$$
p_R(n)=\Pr_{x,r}[A^R(1^n,R(x);r)\in R^{-1}(R(x))].
$$

根据前面的平均概率界，

$$
\mathbb E_R[p_R(n)]\le B(n)=2(q(n)+1)2^{-n}.
$$

令坏事件 $E_n=\{R:p_R(n)\ge n^2 B(n)\}$。Markov 给出 $\Pr_R[E_n]\le1/n^2$，总和有限。因此以概率 1，坏事件只出现有限次。对所选 $R$，$p_R(n)$ 最终小于 $n^2B(n)$，仍为 negligible。

最后，所有 PPT 图灵机是可数的。对每个 $A$，其失败的 oracle 集合概率为 0；所有这样的零概率集合的可数并仍是零概率。因此

$$
\Pr_R[\forall\text{ PPT }A,\ p_R(n)\text{ negligible}]=1.
$$

这比“每个敌手平均单向性成立”强：几乎任意固定随机 oracle 都对所有 uniform PPT 反演器保持单向性。该结论依赖 oracle 世界，不能声称现实的确定性具体散列函数因而信息论安全。

## 14. Black-Box Barriers to Key Exchange

### 14.1 Conditional Impossibility

Impagliazzo–Rudich 类型的论证表明，即使 random oracle 向诚实方提供单向函数，也未必足以支持密钥交换。以下定理是条件性的：

**定理：** 假设现实复杂性类满足 $P=NP$，则在 random oracle model 中不存在对每个 oracle 完美正确、且在随机 oracle 下弱安全的 PPT 密钥交换协议。

所以若有人证明只通过相对化方式由 OWF 构造 KE，就能证明 $P\ne NP$。这是一个 proof barrier；不能将其表述成“已经证明不存在任何 OWF 到 KE 的逻辑蕴含”。经典 Impagliazzo–Rudich 论文还给出相应 oracle separation。

### 14.2 查询集合的核心观察

记实际执行时 Alice、Bob、Eve 查询的输入集合分别为 $Q_A,Q_B,Q_E$；记相应真实问答记录为 $P_Z=\{(u,RO(u)):u\in Q_Z\}$。假设 Alice、Bob 最多分别查询 $a(n),b(n)$ 次。

若 $Q_A\cap Q_B=\varnothing$，两方没有共同的隐藏 oracle 值。若 $Q_A\cap Q_B\subseteq Q_E$，所有共用 oracle 查询均已被窃听者知道，它们也不能提供额外隐藏的共同随机性。只有未被 Eve 发现的交集查询，才可能参与产生隐藏共享秘密。

这只是直觉，不能直接声称在观察到 transcript 后两方视图独立（条件化可能引入相关性）。下面利用 witness-finding 和完美正确性给出严格论证，无需假设直觉独立性。

### 14.3 候选 Alice 视图作为 NP 见证

已观察公开 transcript $\tau$ 与真实 oracle 表 $P_E$，定义一个候选视图 $w=(r'_A,P'_A)$，其中 $P'_A$ 为最多 $a(n)$ 个候选问答对。

验证以下两项：

1. Transcript consistency：以 $r'_A$ 运行 Alice，并用 $P'_A$ 回答所有实际发生的 oracle 查询，检查所有输出消息与 $\tau$ 一致，且 oracle 调用有完整定义。
2. Query consistency：$P'_A$ 自身是函数（重复查询不得得到不同值）；且凡 $u$ 已出现在 $P_E$ 中，$P'_A$ 对 $u$ 的返回必须与真实 $P_E$ 一致。

候选长度有多项式界，所有条件都可以由普通确定性图灵机模拟并检查；验证过程不需要调用真实 random oracle，因为整个模拟使用显式问答列表。故该关系是 NP 关系，而不是 $NP^{RO}$ 关系。真实 Alice 的视图总是一个合法见证。

假设 $P=NP$，Eve 可以用多项式时间见证搜索找出任意一个合法 $w$。这一步正是绕开“不能假设 $P^{RO}=NP^{RO}$”的关键技巧。

### 14.4 Eve 的密钥恢复算法

开始时 $P_E=\varnothing$，候选密钥多重集 $K=\varnothing$。重复 $2b(n)+1$ 次：

1. 根据 $(1^n,\tau,P_E)$，找一份合法候选 Alice 视图 $(r'_A,P'_A)$。
2. 使用该候选表重放 Alice，得到其候选输出密钥 $k'_A$，加入 $K$。
3. 对 $P'_A$ 中每个候选查询输入 $u$，调用真实 oracle 得到 $RO(u)$，并将真实问答加入 $P_E$（已有查询不重复计算）。

循环结束后输出 $K$ 中出现次数最多的密钥。

查询总数不超过 $a(n)(2b(n)+1)$，显式表长度多项式，witness finder 在 $P=NP$ 假设下高效；因而 Eve 是 PPT。

### 14.5 正确性证明：两类迭代

固定真实执行、真实 Bob 视图及其查询集 $Q_B$。考虑某次迭代，在加入新查询前，候选 Alice 查询集记作 $Q'_A$。

**情况一：** $Q'_A\cap Q_B\not\subseteq Q_E$。即有某个 Bob 真实查询尚不在 Eve 的集合中，却出现在候选 Alice 查询里。迭代末尾 Eve 会访问候选表中所有输入，所以至少发现一个新的 Bob 查询。这样的迭代最多 $b(n)$ 次。

**情况二：** $Q'_A\cap Q_B\subseteq Q_E$。构造一个新的确定性 oracle $RO^*$：

- 在 Eve 或真实 Bob 的查询输入上，使用真实 $RO$ 的返回值；
- 在其他候选 Alice 的查询输入上，使用候选表 $P'_A$ 的返回值；
- 对其他所有输入任取固定合法输出，例如同长度全零串。

该 oracle 合法一致：候选表自身一致；在 Eve 已知的输入上与真实 oracle 一致；在 Bob 与候选 Alice 的交集上，因为该交集包含于 Eve 已知集合，同样一致。

在 $RO^*$ 世界中，以真实 Bob 随机带与候选 Alice 随机带执行。Bob 的视图保持真实，Alice 的视图保持候选，彼此的消息都与 $\tau$ 一致，所以可以共同生成该 transcript。完美正确性适用于每个 oracle 和这些随机带，故

$$
k'_A=k_B=k_A.
$$

因此，在 $2b+1$ 轮中至多 $b$ 轮属于情况一，至少 $b+1$ 轮得到真实密钥。多数票必然恢复它，弱安全性被完全破坏。

### 14.6 结论的边界及常见误读

Random Oracle 的一向性由第十三章的信息论查询界保证，而本章的 KE 敌手在条件 $P=NP$ 下成立。于是“从 OWF 普遍构造 KE 的相对化证明”会面临 P vs. NP 的根本障碍。

- 该定理针对共用 oracle、被动敌手、PPT 和完美正确的 KE；近似正确性的情形需要更精细的证明。
- 不可构造性结果通常限制某种证明机制；它不证明 KE 本身不安全，也不否定从 DH、格或一般更强假设构造 KE。
- Merkle puzzles 提供二次查询差异，而非对所有 PPT 的标准安全性。
- 对 ROM 的论证属于理论 oracle 模型，不等同于工程中固定 SHA-2、SHA-3 的安全保证。

## Summary of Results

### A.1 主要结论

| 前提 / 原语 | 可推出 | 关键技术 / 说明 |
|:--|:--|:--|
| 完全正确且扩张消息的安全加密 | 密码学 OWF | 值域计数 + 混合论证 |
| 密码学 OWF | $P\ne NP$ | NP witness-prefix 反演 |
| $P\ne NP$ | 最坏情形 OWF | NP 验证关系构造 |
| OWF | Hardcore bit for $f'(x,r)$ | GL 内积、两两独立、多数投票 |
| OWF | PRG | HILL；OWP 有简单硬核位构造 |
| PRG | OWF | 值域过稀；反演可区分 |
| PRG | PRF | GGM tree；多项式访问节点 hybrid |
| 适当长度的 PRF | PRG、MAC、对称加密 | 不同查询点、随机函数 |
| OWF | 一次签名；一般数字签名存在性 | Lamport OTS / 更强构造 |
| 数字签名 | OWF | 反演 KeyGen 随机带即可伪造 |
| IND-CPA PKE | KE | 加密均匀会话密钥 |
| 完美正确、弱安全 KE | $P\ne NP$ | 一致 transcript 的随机带 witness |
| OMDL 假设成立 | 某类 Schnorr 标准模型归约不存在 | algebraic meta-reduction |
| 随机 oracle + $P=NP$ | 无完美正确的弱安全 KE | 一致候选视图与交集发现 |

**最关键的未知方向：** $P\ne NP$ 是否蕴含密码学 OWF；一般密码学 OWF 是否蕴含 KE 或 PKE。特定归约限制不能被误读为在现实世界中证明了这些反方向的否定命题。

### A.2 复杂性类包含关系

$$
P\subseteq BPP\subsetneq P/poly,\qquad P\subseteq NP,\qquad P\subseteq NP\cap coNP.
$$

$P/poly=BPP/poly$，在非统一建议的定义下可包含不可判定语言。$BPP\subseteq NP$ 未知，$NP\subseteq P/poly$ 未知。$P=NP$ 蕴含 $NP=coNP$。如果存在一个 NP-complete 的问题属于 co-NP，即推出 $NP=coNP$，不必然推出 $P=NP$。

### A.3 安全证明通用模板

1. 写出原语的接口、随机性、正确性及安全游戏；明确敌手 PPT 或非统一模型。
2. 假设违背安全性：存在 PPT 敌手 $A$ 具有非可忽略优势 $\varepsilon(n)$。
3. 构造归约 $B^A$ 接收底层问题挑战；说明如何生成公钥/参数、模拟 oracle、嵌入挑战。
4. 分析模拟是否完美、统计接近或计算不可区分；列出所有 abort 或坏事件并控制概率。
5. 比较优势和运行时间，证明 $\mathrm{Adv}_B$ 非可忽略且 $B$ 为 PPT。
6. 得到与底层假设矛盾的结论；标明适用模型、所需参数和归约类型。

对不可能性证明则将该模板倒转：明确假定归约类型，构造 meta-reduction 或相对 oracle，得到违反另一困难假设或理想世界分离的结论；不要将结论扩大至未被证明排除的所有方法。

## References

- Goldreich, O. and Levin, L. A., *A Hard-Core Predicate for All One-Way Functions*, STOC, 1989. 另见 Trevisan, *Foundations of Cryptography*, 第 9 讲。
- Håstad, J., Impagliazzo, R., Levin, L. A., Luby, M., *A Pseudorandom Generator from Any One-Way Function*, SIAM J. Comput., 1999.
- Goldreich, O., Goldwasser, S., Micali, S., *How to Construct Random Functions*, JACM, 1986.
- Baecher, P., Brzuska, C., Fischlin, M., *Notions of Black-Box Reductions, Revisited*, ASIACRYPT, 2013：[IACR ePrint 2013/101](https://eprint.iacr.org/2013/101)。
- Paillier, P., Vergnaud, D., *Discrete-Log-Based Signatures May Not Be Equivalent to Discrete Log*, ASIACRYPT, 2005：[会议论文](https://www.iacr.org/archive/asiacrypt2005/001/001.pdf)。
- Impagliazzo, R., Rudich, S., *Limits on the Provable Consequences of One-Way Permutations*, STOC, 1989。
