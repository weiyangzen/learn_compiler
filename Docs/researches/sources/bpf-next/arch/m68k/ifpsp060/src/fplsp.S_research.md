# Research: sources/bpf-next/arch/m68k/ifpsp060/src/fplsp.S

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/arch/m68k/ifpsp060/src/fplsp.S`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/arch/m68k/ifpsp060/src/fplsp.S/chunk-9ad72edfd6d6-00001-of-00002_research.md` |
| 2 | 262144-293709 | `Docs/researches/chunks/sources/bpf-next/arch/m68k/ifpsp060/src/fplsp.S/chunk-9ad72edfd6d6-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-9ad72edfd6d6-00001-of-00002`

## `sources/bpf-next/arch/m68k/ifpsp060/src/fplsp.S`

Partial-view research notes for the Motorola 68060 floating-point support package assembly. This chunk contains the public entry veneer, stack/register layout constants, many transcendental/scalar helpers, coefficient/table data, and the shared argument-reduction / polynomial-evaluation machinery.

**Purpose**
- Implements software fallbacks and emulation entry points for 68060 floating-point operations, especially transcendental functions and a few dyadic ops (`sin`, `cos`, `tan`, `atan`, `asin`, `acos`, `exp`, `expm1`, `log*`, `sinh/cosh/tanh`, `scale`, `mod/rem`, `getexp`, `getman`, `sincos`).
- Provides three ABI-facing variants for most monadic functions: single (`...s`), double (`...d`), and extended (`...x`).
- Uses wrapper stubs to normalize calling convention differences, classify operands, and dispatch into shared extended-precision kernels.

**Important symbols / configuration**
- Public branch table at file start: `bra.l _facoss_`, `_fasins_`, `_ftwotoxx_`, etc. This is effectively the exported jump table for the package.
- Stack frame / saved-state layout: `LOCAL_SIZE`, `EXC_*`, `FP_SRC`, `FP_DST`, `USER_FPCR`, `USER_FPSR`, `USER_FPIAR`, `STAG`, `DTAG`, `SPCOND_FLG`.
- Operand tags: `NORM`, `ZERO`, `INF`, `QNAN`, `DENORM`, `SNAN`, `UNNORM`.
- FPSR/FPCR bit definitions and composed masks: `neg_mask`, `ovfl_mask`, `dzinf_mask`, `snaniop_mask`, etc.
- Precision / rounding control constants: `x_mode`, `s_mode`, `d_mode`, `rn_mode`, `rz_mode`, `rm_mode`, `rp_mode`.
- Shared constants/tables:
  - trig reduction/data: `PI`, `PIBY2`, `TWOBYPI`, `PITBL`, `SINA*`, `COSB*`, `TANP*`, `TANQ*`
  - exp/log data: `T1`, `T2`, `LOGOF2`, `INV_L10`, `INV_L2`, `EEXPTBL`, `TEXPTBL`, `LOGTBL`
  - atan table: `ATANTBL`
- Wrapper naming pattern:
  - public ABI wrappers: `_fsins_`, `_fcosd_`, `_fmodx_`, etc.
  - core math kernels: `ssin`, `scos`, `stan`, `satan`, `setox`, `slogn`, `stwotox`, etc.
  - denorm-specialized helpers commonly end in `d`: `ssind`, `scosd`, `setoxd`, `slognd`.

**Dependencies visible in the chunk**
- Wrappers repeatedly call shared helpers such as `tag`, `src_zero`, `src_qnan`, `src_inf`, `t_operr`, `t_dz2`, `t_extdnrm`, `norm`, `unnorm_fix`, `sto_cos`, `ld_pone`, `ld_pzero`, `spi_2`.
- Exception/result finalization is delegated to routines like `t_inx2`, `t_pinx2`, `t_minx2`, `t_catch`, `t_catch2`, `t_ovfl`, `t_unfl`, `t_ovfl2`, `t_unfl2`, `t_ovfl_sc`, `t_resdnrm`; their bodies are not visible here.
- Several algorithms reuse other kernels rather than duplicating logic:
  - `sasin` and `sacos` call `satan`
  - `scosh` calls `setox`
  - `ssinh` / `stanh` call `setoxm1` or `setox`
  - `slog10` / `slog2` call `slogn` or `slognd`

**Integration role**
- This file is a central implementation unit for m68k/68060 FPSP behavior: exported symbols adapt incoming ABI arguments into the internal extended-precision format, then route to reusable kernels and exception plumbing.
- The file mixes ABI glue, numeric kernels, exception protocol, and table data in one translation unit, so symbol ordering and shared scratch-frame conventions matter.
- The branch table plus `align 0x400` suggests binary layout is intentional and likely consumed as a packaged blob or appended component.

**Behavioral structure**
- Monadic wrapper template:
  - save `d0-d1/a0-a1`, FP control/status, `fp0/fp1`
  - zero `FPCR`
  - load input in s/d/x format into `FP_SRC`
  - call `tag`
  - dispatch on `NORM` / `ZERO` / `INF` / `QNAN` / otherwise denorm path
  - restore state and return
- Dyadic wrapper template (`frem`, `fmod`, `fscale` visible):
  - classify both `FP_DST` and `FP_SRC`
  - pass pointers in `a0/a1`
  - dispatch by source tag into shared kernel
- Core math kernels use:
  - compact exponent+mantissa inspection in integer registers for fast range tests
  - table-driven argument reduction for moderate magnitudes
  - slower iterative reduction (`SREDUCEX` / `REDUCEX`) for large arguments
  - hand-scheduled polynomial/rational approximations in extended precision
  - final exception generation through deliberate last FP op plus trap handlers

**Risks / maintenance concerns**
- Extremely stateful code: correctness depends on exact stack offsets, saved-register masks, and FPSR/FPCR handling.
- Wrapper duplication is very high; small fixes must be applied consistently across `s/d/x` variants.
- Many control-flow decisions depend on compacted exponent/mantissa integer comparisons; these thresholds are opaque without careful derivation.
- Exception behavior is part of the contract, not just numeric value. Calls like `t_catch`, `t_inx2`, `t_pinx2`, and deliberate `+ tiny` operations are semantically important.
- Several comments mention 68060-specific quirks and QSP fixes; refactoring without hardware/ABI knowledge is risky.
- This chunk ends mid-helper (`t_dz` comment begins), so exception machinery is incomplete in the visible excerpt.

**Study notes**
- Start by mapping the three layers: exported `_f..._` wrappers, shared kernels (`ssin`, `setox`, `slogn`, etc.), and exception/result helpers.
- The stack-frame defines near the top are the key to reading every later routine.
- `tag` is the operand classifier that gates nearly all wrappers; `norm`/`unnorm_fix` are important supporting primitives.
- `ssin/scos/ssincos`, `stan`, `satan`, `setox`, and `slogn` are the main algorithm exemplars: they show the package’s recurring patterns for range reduction, table lookup, and polynomial evaluation.
- `smod`/`srem` are notable because they implement quotient bookkeeping manually and write quotient bits into `FPSR_QBYTE`.
- Because this is only a partial file view, exception-helper implementations and some referenced helpers may appear later in the same source.

### Chunk 2: `chunk-9ad72edfd6d6-00002-of-00002`

## `sources/bpf-next/arch/m68k/ifpsp060/src/fplsp.S`

Partial chunk of the 68060 floating-point support package. This region is mostly exception/result helpers for transcendental emulation, plus a small set of native-op wrappers and operand normalization utilities.

**Purpose**
- `t_dz`/`t_dz2`, `t_operr`, `t_unfl`/`t_unfl2`, `t_ovfl`/`t_ovfl2`/`t_ovfl_sc`, `t_catch`/`t_catch2`, `t_inx2`/`t_pinx2`/`t_minx2`, `t_extdnrm`, `t_resdnrm` implement IEEE-style divide-by-zero, operand error, underflow, overflow, and inexact-result handling for emulated 68060 FP operations.
- Many handlers deliberately execute a real FP instruction (`fdiv`, `fmul`, `fadd`, `fmove`) after loading `USER_FPCR(%a6)` so the hardware exception machinery can log the event while preserving the intended result in `fp0`.
- The latter half provides result constructors (`src_zero`, `dst_inf`, `src_one`, `spi_2`, `dst_qnan`, `src_qnan`, etc.), special-case dispatch for `fsincos`, `fmod`, `frem`, `fscale`, and low-level mantissa repair (`norm`, `unnorm_fix`).

**Important symbols / configuration**
- State is read and written via frame offsets/macros such as `USER_FPSR(%a6)`, `FPSR_EXCEPT(%a6)`, `FPSR_CC(%a6)`, `FPSR_QBYTE(%a6)`, `FPCR_ENABLE(%a6)`, `USER_FPCR(%a6)`, `EXC_FP0(%a6)`, `SRC_EX(%a0)`, `DST_EX(%a1)`, `LOCAL_EX/HI/LO`, `FTEMP_EX/HI/LO`, `DTAG(%a6)`.
- Bit masks drive status synthesis: `dzinf_mask`, `neg_mask`, `opnan_mask`, `unfinx_mask`, `ovfinx_mask`, `ovfl_inx_mask`, `inx2a_mask`, `inex2_mask`, `nan_bmask`, `inf_bmask`, `z_bmask`, `neg_bmask`, plus tag values like `ZERO`, `INF`, `DENORM`, `QNAN`, `NORM`.
- Constants are embedded as extended/single values for controlled exception generation or canned returns: `pls_huge`, `mns_huge`, `pls_tiny`, `mns_tiny`, `ppiby2`, `mpiby2`.
- `_fadds_`/`_faddd_`/`_faddx_` through `_fintrzx_` are ABI-facing entry points that wrap native 68060 FP instructions and carefully clear/restore `fpcr` around operand loads for single/double formats.

**Dependencies and integration role**
- This code depends on a larger emulation framework supplying the stack/frame layout, operand tags, and external labels such as `smod`, `srem`, `sscale`, `qnan`.
- Integration is tight with OS/FPU exception recording: handlers often preserve the user-visible result (`EXC_FP0` restore, sign-specific canned values) while causing a side-effecting FP operation in another register (`fp1`/`fp2`).
- `t_ovfl_sc` is specialized for `fscale`; it calls `norm` on a scratch copy (`FP_SCR0`) to decide whether `INEX2` must be preserved based on rounding precision encoded in `%d0`.
- `norm` and `unnorm_fix` are utility routines for extended-precision mantissa normalization/repair, using `bfffo`/`bfextu` bitfield instructions and returning a corrected operand classification.

**Risks / sharp edges**
- Extremely ABI- and layout-sensitive: wrong offsets, tag encodings, or register expectations will silently corrupt FP state.
- Exception generation relies on exact hardware behavior of specific FP instructions (`±1 / 0`, `INF * 0`, tiny* tiny, huge* huge, `1 + tiny`); portability outside the intended 68060 FPU environment is effectively nil.
- Several helpers intentionally preserve only selected registers; callers must honor the implicit clobber contract (`fp1`, `fp2`, `%d0/%d1/%d2/%d3`, `%a0` in some paths).
- `t_catch*` and related paths merge live `%fpsr` back into `USER_FPSR`, so ordering matters; calling them at the wrong point would double-count or lose exception bits.
- `unnorm_fix` changes both exponent and mantissa in place; callers must not reuse the pre-fixed operand view.

**Study notes**
- Read this chunk as “result shaping + exception replay”: most routines first set software FPSR bits, then optionally trigger the matching hardware exception if enabled.
- Sign handling is centralized and simple: many entry points just inspect `SRC_EX` or `DST_EX` and branch to shared loaders like `ld_pzero`, `ld_minf`, `ld_mone`.
- The `smod_*`, `srem_*`, `sscale_*`, `sop_sqnan`, and `ssincos*` families are dispatch veneers based on operand tags; the actual arithmetic bodies are elsewhere.
