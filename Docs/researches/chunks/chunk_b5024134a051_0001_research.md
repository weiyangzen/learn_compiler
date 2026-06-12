# Chunk Research: chunk_b5024134a051_0001

Source path: `sources/linux/arch/m68k/ifpsp060/src/fplsp.S`
Line range: 1-9822

## Overview

This chunk is the first 9,822 lines of Motorola's M68060 floating-point library support package source `fplsp.S`. It starts with the 060ILSP branch-table ABI, defines the shared stack-frame layout and floating-point status/control constants, implements public wrappers for most transcendental and selected dyadic operations, and contains the core software kernels for trigonometric, inverse trigonometric, exponential, logarithmic, scaling, remainder, and operand-tagging behavior.

The requested range is not the whole file. It stops immediately after the `qnan` constant and the first comment line for `t_dz()`, before most exception-finalization helpers and simple arithmetic entry points. Many visible routines therefore end by branching to handlers such as `t_inx2`, `t_catch`, `t_operr`, `src_zero`, and `norm` whose implementations are outside this chunk.

## APIs

The first API surface is a fixed branch table near the file top. Each table slot is a `bra.l` to a public routine followed by a zero `short`, and the table is padded with `align 0x400`. Visible branch-table entries include acos/asin/atan/atanh/cos/cosh/exp/expm1/getexp/getman/log/log1p/log10/log2/mod/rem/scale/sin/sincos/sinh/tan/tanh/10**x/2**x plus basic arithmetic, abs, neg, sqrt, int, and intrz entries. Some branch-table targets are defined inside this chunk, while basic arithmetic targets such as `_fadds_`, `_faddd_`, `_faddx_`, `_fsubs_`, `_fmuls_`, `_fdivs_`, `_fabss_`, `_fnegs_`, `_fsqrts_`, `_fints_`, and `_fintrzs_` are only referenced here and are implemented later in the file.

This chunk defines public single/double/extended entry wrappers for these operations:

- Monadic transcendental operations: `_fsins_`, `_fsind_`, `_fsinx_`, `_fcoss_`, `_fcosd_`, `_fcosx_`, `_fsinhs_`, `_fsinhd_`, `_fsinhx_`, `_flognp1s_`, `_flognp1d_`, `_flognp1x_`, `_fetoxm1s_`, `_fetoxm1d_`, `_fetoxm1x_`, `_ftanhs_`, `_ftanhd_`, `_ftanhx_`, `_fatans_`, `_fatand_`, `_fatanx_`, `_fasins_`, `_fasind_`, `_fasinx_`, `_fatanhs_`, `_fatanhd_`, `_fatanhx_`, `_ftans_`, `_ftand_`, `_ftanx_`, `_fetoxs_`, `_fetoxd_`, `_fetoxx_`, `_ftwotoxs_`, `_ftwotoxd_`, `_ftwotoxx_`, `_ftentoxs_`, `_ftentoxd_`, `_ftentoxx_`, `_flogns_`, `_flognd_`, `_flognx_`, `_flog10s_`, `_flog10d_`, `_flog10x_`, `_flog2s_`, `_flog2d_`, `_flog2x_`, `_fcoshs_`, `_fcoshd_`, `_fcoshx_`, `_facoss_`, `_facosd_`, `_facosx_`, `_fgetexps_`, `_fgetexpd_`, `_fgetexpx_`, `_fgetmans_`, `_fgetmand_`, `_fgetmanx_`, `_fsincoss_`, `_fsincosd_`, and `_fsincosx_`.
- Dyadic operation wrappers: `_frems_`, `_fremd_`, `_fremx_`, `_fmods_`, `_fmodd_`, `_fmodx_`, `_fscales_`, `_fscaled_`, and `_fscalex_`.
- Internal callable kernels exported with `global`: `ssin`, `scos`, `ssind`, `scosd`, `ssincos`, `ssincosd`, `stan`, `stand`, `satan`, `satand`, `sasin`, `sasind`, `sacos`, `sacosd`, `setox`, `setoxd`, `setoxm1`, `setoxm1d`, `sgetexp`, `sgetexpd`, `sgetman`, `sgetmand`, `scosh`, `scoshd`, `ssinh`, `ssinhd`, `stanh`, `stanhd`, `slogn`, `slognd`, `slognp1`, `slognp1d`, `satanh`, `satanhd`, `slog10`, `slog10d`, `slog2`, `slog2d`, `stwotox`, `stwotoxd`, `stentox`, `stentoxd`, `sscale`, `smod`, `srem`, and `tag`.

The wrapper calling convention is consistent: arguments arrive on the caller stack at offsets from `%a6` after `link %a6,&-LOCAL_SIZE`; single/double inputs are loaded with `fmov.s` or `fmov.d`, extended inputs are copied as three longwords; operands are stored in local extended slots (`FP_SRC`, `FP_DST`), classified by `tag`, and the result is returned in `%fp0`. `fsincos` is special because its internal kernel produces sine/cosine in `%fp0/%fp1`, then the wrapper swaps stack-saved FP registers before returning so the public register ordering matches the package ABI.

## Control Flow

Lines 561-4889 are generated-looking public templates. Each monadic wrapper saves `%d0-%d1/%a0-%a1`, user `%fpcr/%fpsr`, and `%fp0/%fp1`; clears the FPCR for internal extended round-to-nearest work; loads the source operand; calls `tag`; clears selected saved FPSR bits with `andi.l &0x00ff00ff,USER_FPSR(%a6)`; passes the original rounding mode/precision in `%d0`; dispatches on `STAG`; restores registers; and returns. Dispatch is mostly:

- `NORM` -> the operation-specific normalized kernel, such as `ssin`, `scos`, `slogn`, `setox`, or `satan`.
- `ZERO` -> a simple special handler or constant loader, such as `src_zero`, `ld_pone`, `ssincosz`, or `ld_pzero`.
- `INF` -> operation-specific infinity behavior, such as `src_inf`, `sopr_inf`, `spi_2`, `setoxm1i`, `src_one`, `t_operr`, or `ssincosi`.
- `QNAN` -> `src_qnan` or `ssincosqnan`.
- Other visible non-normal values -> denormal kernels such as `ssind`, `slognd`, `setoxd`, `sgetmand`, or the dyadic source-denormal handlers.

The dyadic wrappers follow the same prologue/epilogue but classify both destination and source operands into `DTAG` and `STAG`. Their main branch is on the source tag, with the destination tag left available to later `smod_*`, `srem_*`, and `sscale_*` special-case helpers. The core dyadic arithmetic for normal and denormal finite operands is in `smod`, `srem`, and `sscale`.

The trigonometric kernels use fast and slow argument reduction. For `ssin`, `scos`, and `ssincos`, small finite arguments below roughly `2**(-40)` return `x` or `1`; usual arguments below `15*pi` reduce via `PITBL`; larger finite arguments use `SREDUCEX`, an iterative extended-precision reduction by multiples of `pi/2`. Reduced arguments are evaluated with split polynomial forms using coefficients `SINA*` and `COSB*`, with quadrant/sign selection controlled by the integer quotient. `stan` uses analogous `PITBL` reduction and `REDUCEX`, then evaluates either `tan(r)` or `-cot(r)` using rational polynomials `TANP*` and `TANQ*`.

The inverse trig kernels are layered. `satan` has three paths: table-driven `atan(F)+atan(u)` for `1/16 <= |x| < 16`, a small odd polynomial for smaller values, and `sign*pi/2 + atan(-1/x)` or `sign*(pi/2 - tiny)` for large values. `sasin` calls `satan` on `x/sqrt((1-x)(1+x))`, with exact `+-pi/2` for `|x| == 1` and invalid operation for `|x| > 1`. `sacos` calls `satan` on `sqrt((1-x)/(1+x))`, doubles the result, returns zero or pi at `x == +-1`, and raises invalid operation for out-of-domain inputs. `satanh` builds `z = 2|x|/(1-|x|)`, calls `slognp1`, scales by signed one-half, and uses divide-by-zero or invalid operation at and beyond `|x| == 1`.

The exponential family uses range reduction by multiples of `log(2)/64`, table reconstruction from `EEXPTBL` or `TEXPTBL`, and polynomial approximations for `exp(r)-1`. `setox` implements `exp(x)` with small, normal, near-overflow, and definite overflow/underflow paths. `setoxm1` implements `exp(x)-1`, with separate high-accuracy logic for `|x| < 1/4`, table reconstruction for medium arguments, and saturation toward `-1 + tiny` for very negative arguments. `stwotox` and `stentox` share the `expr` reconstruction path after translating `2**x` or `10**x` into the same `2**(M+M') * 2**(j/64) * exp(r)` form.

The log family uses table and near-one algorithms. `slogn` normalizes `x` into `2**k * y`, chooses a nearby `F` from a 64-entry `LOGTBL`, computes `u=(y-F)/F` via tabulated `1/F`, and reconstructs `k*log(2)+log(F)+log(1+u)`. Near one it uses the odd polynomial in `u=2(x-1)/(x+1)`. `slognd` first normalizes denormal inputs manually using `bfffo` and adjusts the exponent offset. `slognp1` either returns tiny signed inputs directly, handles `1+x` near one with extra cancellation care, or falls back into the shared log paths. `slog10`/`slog2` call natural log and multiply by `1/log(10)` or `1/log(2)`, with a fast exact power-of-two path for `slog2`.

`sscale` truncates the source exponent operand to an integer scale amount, normalizes denormal destinations when needed, synthesizes a power-of-two factor, and multiplies under the user's FPCR so `t_catch2` can reconcile overflow/underflow/denormal cases. `smod` and `srem` implement binary long-division style remainder: normalize absolute `X` and `Y`, compute quotient bits and remainder via shifts/subtractions, handle IEEE remainder tie-to-even behavior, restore signs, store the quotient byte in `FPSR_QBYTE`, and finish through exception catch paths.

`tag` is the final complete routine in the chunk. It classifies extended-format memory operands by exponent, j-bit, and mantissa into `NORM`, `ZERO`, `INF`, `QNAN`, `DENORM`, or unnormalized paths. It calls `unnorm_fix` for exponent-nonzero values with a clear j-bit, but `unnorm_fix` is outside this chunk.

## State

The stack frame is defined by `LOCAL_SIZE = 192` and a base `LV = -LOCAL_SIZE`. The code uses fixed offsets under `%a6` for saved integer registers, saved FP registers, user FPCR/FPSR/FPIAR, source/destination extended operands, FP scratch operands, integer scratch slots, tag bytes, condition code bytes, quotient byte, and special condition flags. These offsets are shared by almost every wrapper and kernel, so local layout is a hard ABI inside this assembly file.

The code keeps the user FPCR/FPSR separate from internal computation state. Most kernels run with FPCR cleared, then restore user precision and rounding immediately before the final operation that should raise/capture architectural exceptions. A one-byte "last operation" code in `%d1` (`FMUL_OP`, `FDIV_OP`, `FADD_OP`, or `FMOV_OP`) is passed to catch handlers so later exception code can interpret the final FP operation.

Important mutable local state includes:

- `STAG` and `DTAG`, operand type bytes returned by `tag`.
- `FPSR_CC`, `FPSR_QBYTE`, `FPSR_EXCEPT`, and `FPSR_AEXCEPT` shadow fields in `USER_FPSR`.
- `FP_SRC`, `FP_DST`, `FP_SCR0`, and `FP_SCR1`, which hold extended operands and synthesized constants.
- Operation-specific aliases such as `ADJN`, `INT`, `ENDFLAG`, `SCALE`, `ADJSCALE`, `SC`, `ONEBYSC`, `ADJK`, `SignX`, `SignY`, `SignQ`, `Mod_Flag`, and `Sc_Flag`.
- Temporarily saved FPU registers on `%sp`, especially `%fp2-%fp5` in reduction and polynomial paths.

Large static state is embedded as tables and coefficients: `PITBL`, `ATANTBL`, `EEXPTBL`, `LOGTBL`, `TEXPTBL`, polynomial coefficients for sin/cos/tan/atan/exp/log families, and constants such as `PI`, `PIBY2`, `TWOBYPI`, `LOG2`, `LOG10`, `INV_L2`, and `INV_L10`.

## Dependencies

This chunk depends on the m68k/68060 assembler dialect supporting Motorola syntax including `set`, `global`, `link`, `movm.l`, `fmovm.x`, `fmovm.l`, `fmov.x`, `fb*` floating branches, `bfffo`, and PC-relative table addressing. It assumes the 68881/68040-style FPU register model exposed on 68060 plus software emulation for unsupported or unimplemented cases.

Internal dependencies visible in this chunk are dense. The public wrappers call `tag` and then call operation kernels. The higher-level kernels call each other: `sasin`, `sacos`, and `satanh` call `satan` or `slognp1`; `scosh`, `ssinh`, and `stanh` call `setox` or `setoxm1`; `slog10`, `slog2`, and their denormal variants call `slogn`/`slognd`; `stwotox` and `stentox` share `expr`.

Many required helpers are referenced but not implemented within the requested range. These include exception result handlers (`t_dz`, `t_operr`, `t_unfl`, `t_ovfl`, `t_catch`, `t_catch2`, `t_inx2`, `t_pinx2`, `t_minx2`, `t_extdnrm`, `t_resdnrm`), special operand loaders/propagators (`src_zero`, `dst_zero`, `src_inf`, `dst_inf`, `sopr_inf`, `setoxm1i`, `src_one`, `ld_pone`, `ld_pzero`, `spi_2`, `ssincosz`, `ssincosi`, `ssincosqnan`, `sop_sqnan`), dyadic source/destination special-case dispatchers (`smod_snorm`, `smod_szero`, `smod_sinf`, `smod_sdnrm`, `srem_snorm`, `sscale_snorm`, and peers), and normalization helpers (`norm`, `unnorm_fix`). They are later in the same source file, beyond line 9822.

The branch table also depends on later arithmetic entry points for add/sub/mul/div/abs/neg/sqrt/int/intrz. Those entries are part of the public table but are not defined in this chunk.

## Risks

- The branch table is position-sensitive ABI. Reordering, removing padding, or changing the `bra.l` plus `short 0x0000` pattern can break callers that branch by table offset.
- The local frame offsets are shared globally by hand-written assembly. Any offset drift can corrupt operands, saved registers, FPSR/FPCR shadows, or exception metadata.
- The code relies on exact final-instruction sequencing for exception capture. Moving `fmov.l %d0,%fpcr`, changing the "last operation" byte, or inserting extra FP instructions before a `t_*` branch can change flags and traps.
- Constants and table entries are precision-critical. Many comments explicitly rely on split high/low constants, exact products, cancellation, or table values with special low-bit properties.
- The wrapper tag dispatch appears to handle `NORM`, `ZERO`, `INF`, `QNAN`, and "else denorm"; `SNAN` and `UNNORM` handling depends on `tag`, `unnorm_fix`, and later NaN/special-case routines. A naive reading could miss signaling NaN behavior because `tag` returns `QNAN` for visible NaN classification in this chunk.
- Several kernels call other kernels with temporary operands stored on the stack and `%d0` forced to zero for internal round-to-nearest extended precision. Stack cleanup and user FPCR restoration are fragile around these calls.
- `smod`/`srem` normalize denormal operands manually and maintain quotient bits in integer registers. Off-by-one exponent bias changes or quotient-byte sign mistakes would affect IEEE remainder semantics.
- The chunk boundary cuts before exception handlers, so final flag, trap, NaN payload, denormal result, and overflow/underflow behavior cannot be fully validated from this chunk alone.

## Unresolved Cross-Chunk References

- Lines after 9822 define the exception and result-finalization routines that most kernels branch to; without them, the exact FPSR accrued bits, trap enable behavior, NaN construction, rounding, and denormal handling remain unresolved.
- `norm` and `unnorm_fix` are referenced by `sgetexpd`, `sgetmand`, `sscale`, and `tag`, but their implementations are outside the requested range.
- Special-case source/destination routines for zeros, infinities, NaNs, sincos paired results, and dyadic operation dispatch are referenced before being defined later.
- Basic arithmetic branch-table entries are visible but their implementations begin after the requested chunk.
- The comment at line 9822 starts the `t_dz()` section but the actual `t_dz` code is outside the chunk, so divide-by-zero behavior for log/atanh paths is only a visible dependency here.
