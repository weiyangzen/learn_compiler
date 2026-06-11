## `sources/bpf-next/arch/m68k/ifpsp060/src/fpsp.S` (chunk 2/3)

This chunk is the core of the Motorola 68060 FPSP transcendental/emulation layer. It implements high-level math entry points (`stanh`, `slogn`, `slognp1`, `satanh`, `slog10`, `slog2`, `stwotox`, `stentox`, `smovcr`, `sscale`, `smod`, `srem`) plus a large amount of shared exception handling, operand classification, dispatch, and software emulation for unsupported FPU operations (`fmul`, `fdiv`, `fin`, `fneg`, `fabs`, `fadd`, `fsub`, `fsqrt`, `fcmp`, `ftst`, `fint`, `fintrz`, `_fdbcc`).

**Important symbols and tables**
- Math/transcendental front doors:
  - `stanh`/`stanhd`: tanh for normal/denormal inputs.
  - `slogn`, `slognd`, `slognp1`, `slognp1d`: `log(x)` and `log(1+x)`.
  - `satanh`, `satanhd`: inverse hyperbolic tangent.
  - `slog10`, `slog10d`, `slog2`, `slog2d`: base-10/base-2 logs layered on `slogn`/`slognd`.
  - `stwotox`, `stwotoxd`, `stentox`, `stentoxd`: `2^x` and `10^x`.
  - `smovcr`: ROM constant loader with rounding-sensitive tables.
  - `sscale`, `smod`, `srem`: emulation of `FSCALE`, `FMOD`, `FREM`.
- Polynomial/table data:
  - `LOGOF2`, `LOGA1..LOGA6`, `LOGB1..LOGB5`, `LOGTBL`, `LTHOLD`: log/log1p approximations and lookup table data.
  - `INV_L10`, `INV_L2`: conversion from natural log to log10/log2.
  - `L2TEN64`, `L10TWO1`, `L10TWO2`, `LOG10`, `LOG2`, `EXPA1..EXPA5`, `TEXPTBL`: exp/reconstruction constants for `2^x` and `10^x`.
  - `PIRN`, `PIRZRM`, `PIRP`, `SMAL*`, `BIG*`: `FMOVCR` constant tables keyed by rounding mode/precision.
  - `tbl_unf_cc`, `tbl_unf_result`: default underflow-result selection.
  - `tbl_unsupp`: opcode-extension dispatch table for unsupported FPU ops.
  - Many per-op dispatch tables: `tbl_fmul_op`, `tbl_fdiv_op`, `tbl_fadd_op`, `tbl_fsub_op`, `tbl_fcmp_op`, `tbl_fsglmul_op`, `tbl_fsgldiv_op`, `tbl_fdbcc`.
- Scratch/layout aliases:
  - `FP_SCR0`, `FP_SCR1`, `L_SCR*`, `USER_FPSR`, `FPSR_CC`, `FPSR_QBYTE`, `FPCR_ENABLE`, `SRC_*`, `DST_*`, `STAG`, `DTAG`, etc. These are central ABI-like offsets into an exception frame/work area, but their definitions are outside this chunk.

**Dependencies and integration role**
- The chunk depends heavily on helper routines and symbols that are referenced but not defined here: `setox`, `setoxm1`, `_round`, `norm`, `ovf_res`, `unf_res`, `unf_res4`, `fgen_except`, and tag/mask constants such as `ZERO`, `INF`, `DENORM`, `QNAN`, `SNAN`, `neg_mask`, `ovfl_inx_mask`.
- Integration model is consistent:
  - Public `f*` entry points first branch on operand tags (`STAG`, `DTAG`) to fast-path zeros/infinities/NaNs/denormals.
  - Normal operands are scaled into safe exponent ranges (`scale_to_zero_src`, `scale_to_zero_dst`, `scale_sqrt`, `addsub_scaler2`) so hardware `fadd/fmul/fdiv/fsqrt/...` can be used without trapping prematurely.
  - Results are then rescaled, and software exception bookkeeping is applied through `USER_FPSR`, `t_*` helpers, or `fgen_except`.
- `tbl_unsupp` shows this file is also the opcode decoder target for unsupported 68060 FPU instructions, not just a math library.

**Behavioral patterns**
- Transcendental implementations are table/polynomial based and carefully split by magnitude ranges to preserve monotonicity and ulp bounds.
  - `stanh` switches among `x`, `expm1`-based rational form, `exp`-based asymptotic form, and `1 - tiny`.
  - `slogn`/`slognp1` use near-1 odd-polynomial paths and otherwise a `Y = 2^k * F * (1+u)` reconstruction with `LOGTBL`.
  - `stwotox`/`stentox` quantize to `N/64 + r`, fetch `2^(j/64)` from `TEXPTBL`, and approximate `exp(r)`.
- Exception helpers centralize IEEE/FPSR behavior:
  - `t_dz`, `t_operr`, `t_extdnrm`, `t_unfl`, `t_ovfl`, `t_catch`, `t_inx2`, etc.
  - NaN routing is explicit: `res_qnan`, `res_snan`, `src_qnan`, `dst_qnan`, with destination QNaN precedence visible in dyadic cases.
- `smovcr` is effectively a software implementation of `FMOVCR`, including exact/inexact classification by constant and rounding mode.
- `sscale`, `smod`, `srem`, and `_fdbcc` show this file is broader than transcendental functions; it also emulates more complex FPU instructions and condition-code behavior.

**Risks**
- The code is extremely stateful: correctness depends on scratch-frame offsets, saved FPCR/FPSR semantics, and precise stack cleanup (`fmovm` saves/restores, manual pushes/pops).
- Magic constants dominate range checks and table indexing; any mismatch with data layout or exponent encoding would silently corrupt results.
- Denormal handling is especially fragile: many paths normalize mantissas manually with `bfffo`, adjust exponents by hand, and sometimes synthesize exceptional operands (`fp1` EXOP).
- Several operations intentionally re-execute with different rounding modes (`RZ` probes) to disambiguate near-overflow/underflow cases; these are correctness-critical and hard to audit.
- `tbl_unsupp` and related dispatch tables are ABI-sensitive: index meanings must match decoded extension words exactly.

**Study notes**
- Read this chunk in layers:
  1. Operand-class dispatch (`f*` wrappers by `STAG/DTAG`).
  2. Shared exception helpers (`t_*`, `res_*`, NaN/zero/inf loaders).
  3. Scaling helpers (`scale_*`, `addsub_scaler2`).
  4. Per-instruction emulators (`fmul`, `fdiv`, `fadd`, `fsub`, `fsqrt`, etc.).
  5. Higher transcendental routines built on the above (`slogn`, `stwotox`, `stanh`).
- `fp0` is almost always the architectural result register; `fp1` is often the exceptional operand (`EXOP`) return path when traps are enabled.
- The comments are unusually valuable here: many routines include algorithm/accuracy notes that explain why the branching structure and constants look the way they do.
