# Research: sources/bpf-next/arch/m68k/ifpsp060/src/pfpsp.S

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/arch/m68k/ifpsp060/src/pfpsp.S`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/arch/m68k/ifpsp060/src/pfpsp.S/chunk-06ced14661f0-00001-of-00002_research.md` |
| 2 | 262144-462530 | `Docs/researches/chunks/sources/bpf-next/arch/m68k/ifpsp060/src/pfpsp.S/chunk-06ced14661f0-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-06ced14661f0-00001-of-00002`

## `sources/bpf-next/arch/m68k/ifpsp060/src/pfpsp.S`

Partial-view notes for chunk `0-262144` only.

- **Purpose:** Motorola 68060 FPSP assembly implementing software handling for FPU exceptions and unsupported FP operations. This chunk is the front half of the package: entry table/callout stubs, exception handlers, effective-address emulation, FP move emulation, operand classification, scaling/rounding helpers, and part of arithmetic emulation (`fmul` begins here).

- **Important symbols/configuration:**
  - `_060FPSP_TABLE` is the ABI-facing branch table. Offsets like `_off_ovfl`, `_off_done`, `_off_imr`, `_off_dmw` define indirect call targets for OS integration.
  - `_fpsp_done`, `_real_*`, `_imem_read*`, `_dmem_*` are small stubs that indirect through `_060FPSP_TABLE`; this is the main decoupling layer between package code and platform handlers/memory helpers.
  - Large `set` block defines stack-frame layout (`EXC_*`, `USER_FP*`, scratch slots), FP tags (`NORM`, `DENORM`, `SNAN`, etc.), FPSR/FPCR bit masks, vector offsets, and rounding/precision constants. These are effectively the file’s internal ABI.
  - Constant data includes `PI`, `PIBY2`, `TWOBYPI`, `T1`, `T2`, overflow-result tables, `tbl_unsupp`, `tbl_fmovm_size`, and `tbl_fmovm_convert`.

- **Main integration role in this chunk:**
  - Exception entrypoints:
    - `_fpsp_ovfl`, `_fpsp_unfl`: emulate disabled overflow/underflow, synthesize exceptional operands when enabled, and redirect to `_real_ovfl`, `_real_unfl`, `_real_inex`, or `_real_trace`.
    - `_fpsp_unsupp`: handles unimplemented data types/formats, including packed paths and opclass 3 move-outs.
    - `_fpsp_effadd`: emulates unimplemented effective-address forms, including immediate extended/packed operands and `fmovm`.
    - `_fpsp_operr`, `_fpsp_snan`, `_fpsp_inex`, `_fpsp_dz`, `_fpsp_fline`: repair saved operands and/or emulate missing move-out side effects before tail-calling OS handlers.
  - Instruction decoding is driven by `EXC_OPWORD`/`EXC_CMDREG` bit extraction and `tbl_unsupp` dispatch.
  - The code updates system exception frames in-place, including vector offsets, stacked PC/SR, and special supervisor-stack cases like `-(a7)` / `(a7)+`.

- **Visible dependencies:**
  - External/helper symbols referenced in this chunk include `_imem_read`, `_imem_read_word`, `_imem_read_long`, `_dmem_read`, `_dmem_write`, `_dmem_write_{byte,word,long}`, `load_fpn1`, `load_fpn2`, `store_fpreg`, `store_dreg_{b,w,l}`, `fetch_dreg`, `decbin`, `bindec`, `inc_areg`, `dec_areg`, `restore`, and OS callouts `_real_*`.
  - Arithmetic helpers are shared internally across handlers: `fix_skewed_ops`, `unnorm_fix`, `set_tag_x/d/s`, `norm`, `_denorm`, `_round`, `ovf_res`, `unf_res`, `dst_sgl`, `dst_dbl`, `fout`, `fmovm_dynamic`, `fmovm_ctrl`, `fmovm_calc_ea`.

- **Notable implementation details:**
  - `fix_skewed_ops` and `funimp_skew` compensate for 68060 hardware quirks where saved single/double operands in exception state are not in canonical extended format.
  - `fout` centralizes FP register-to-memory/data-register emulation for opclass 3, including integer conversions, s/d/x/packed stores, exception synthesis, and access-error handoff.
  - `fmovm_dynamic`/`fmovm_calc_ea` implement full effective-address decoding, including indexed/memory-indirect addressing and supervisor-stack special handling.
  - Rounding/denormal code is explicit bit-level software FP work: `dnrm_lp`, `_round`, `ext_grs`, `norm`, `unf_res`, `ovf_res`.

- **Risks / maintenance hazards:**
  - Very high coupling to exact 68060 exception-frame layout and FPU save-frame encoding; small offset mistakes would silently corrupt control flow or trap state.
  - Many special cases for supervisor mode and stack-pointer EA modes (`mia7_flg`, `mda7_flg`) manually rewrite exception frames; these are brittle.
  - Several comments acknowledge hardware bugs or imperfect behavior, e.g. bogus underflow on smallest normalized multiply and “incorrect” packed/SNAN handling in some enabled-exception paths.
  - `tbl_unsupp` contains many self-referential placeholders for unsupported transcendentals; callers must not dispatch unsupported opcodes into those entries without higher-level guarding.
  - The chunk ends mid-routine (`fmul_unfl_ena` path), so arithmetic-emulation behavior is incomplete from this view.

- **Study notes:**
  - Read this file in layers:
    1. `_060FPSP_TABLE` and the `_real_*`/memory stubs to understand the package ABI.
    2. Stack layout/constants (`EXC_*`, `USER_FP*`, tag/mask definitions).
    3. Exception handlers (`_fpsp_*`) as state machines that decode instruction class, emulate, then either normalize state or synthesize a new exception.
    4. Shared helpers: operand repair/tagging, EA calculation, move-out emulation, rounding/denorm.
  - The code uses `%a6` frame-relative storage as its working context; following `FP_SRC`, `FP_DST`, `USER_FPSR`, and `EXC_EXTWPTR` is the fastest way to track handler flow.
  - `tbl_unsupp` is the core opcode-to-emulation dispatch table for opclass 0/2 math in this reduced package; unsupported transcendentals are intentionally absent here.

### Chunk 2: `chunk-06ced14661f0-00002-of-00002`

## `sources/bpf-next/arch/m68k/ifpsp060/src/pfpsp.S` (chunk 2/2)

**Purpose**
This chunk is the back half of the 68060 FPSP assembly for m68k floating-point emulation. It implements core arithmetic and conversion paths for exceptional or precision-sensitive cases: multiply/divide/add/subtract/sqrt, unary ops (`fmove` in, `fneg`, `fabs`, `ftst`, `fint`, `fintrz`), single-precision-only opclasses (`fsglmul`, `fsgldiv`), register/memory helpers, packed-decimal conversion, and access-fault recovery.

**Important symbols and control state**
- Scratch operands and temporaries: `FP_SCR0`, `FP_SCR1`, `FP_SRC`, `FP_DST`, `L_SCR1..3`.
- User-visible FP state: `USER_FPSR`, `USER_FPCR`, `USER_FPIAR`, `FPCR_ENABLE`, `FPSR_CC`, `FPSR_EXCEPT`.
- Operand metadata: `STAG`, `DTAG`, `SRC_EX/HI/LO`, `DST_EX/HI/LO`; many dispatch tables key off tag encodings.
- Precision / rounding selection is carried in `d0` and persisted to `L_SCR3(%a6)`. Code repeatedly masks:
  - `0xc0` for precision class
  - `0x30` for rounding mode
  - injects `s_mode`, `d_mode`, `rz_mode`, `rm_mode`.
- Exception helpers and default-result builders are external: `norm`, `scale_to_zero_src`, `scale_to_zero_dst`, `scale_sqrt`, `addsub_scaler2`, `unf_res`, `unf_res4`, `ovf_res`, `res_qnan`, `res_snan`, `res_operr`, plus 1-op variants.

**Arithmetic/emulation structure**
- Common pattern for `fmul`, `fdiv`, `fadd`, `fsub`, `fsqrt`, `fneg`, `fabs`, and `fin`:
  1. Save requested precision/mode.
  2. Fast-dispatch by operand tags through dense jump tables.
  3. For normal/denormal operands, rescale exponents so a hardware FP op can run without trapping.
  4. Execute the real FPU instruction with selected `FPCR`.
  5. Inspect `FPSR`, merge status into `USER_FPSR`, then reconstruct the final exponent or build default overflow/underflow results.
  6. If exception enable bits require it, also synthesize an extended-precision exception operand in `fp1`.
- Boundary cases near the smallest normalized or largest finite value are handled by “maybe overflow/underflow” paths that rerun with `RZ` to disambiguate “rounded into range” vs “true exception”.
- Zero/Inf/NaN behavior is mostly table-driven and reuses shared handlers like `fmul_zero`, `fdiv_inf_load`, `fadd_inf_src`, `res_qnan`, etc.
- `fcmp` is special: it mostly delegates to real `fcmp`, but explicitly normalizes denormals for comparison and clears the `N` condition bit after NaN handlers because compare semantics differ from arithmetic-result NaN handling.

**Conversions and decimal support**
- `get_packed` fetches 12-byte packed-decimal operands from memory, classifies INF/NaN/zero cheaply, and calls `decbin` for ordinary values.
- `decbin` converts packed BCD to extended binary FP:
  - parses BCD exponent and mantissa,
  - normalizes representation by appending/stripping zeros,
  - computes powers of ten using `PTENRN/PTENRM/PTENRP`,
  - chooses the power-table rounding direction from operand sign, exponent sign, and user rounding mode via `RTABLE`,
  - scales mantissa and reports inexactness via `USER_FPSR`.
- `bindec` does the reverse conversion from extended binary to packed decimal:
  - handles denorm normalization explicitly,
  - estimates decimal exponent (`ILOG`),
  - derives output length from k-factor,
  - computes scaling factor with rounding-policy table `RBDTBL`,
  - rounds via `fint`,
  - converts mantissa/exponent digits with `binstr`,
  - writes sign/exponent fields into packed format.
- `binstr` is a digit generator that repeatedly multiplies a 64-bit binary fraction by 10 and emits packed BCD digits.

**Register / state integration helpers**
- `fetch_dreg`, `store_dreg_{l,w,b}`, `inc_areg`, `dec_areg`, `load_fpn1`, `load_fpn2`, `store_fpreg` bridge emulator state in the exception frame with live CPU/FPU registers.
- These routines rely on exact knowledge of which registers are already stacked (`d0/d1/a0/a1/a6/a7`, `fp0/fp1` in some cases) versus still live.
- A7 handling is special-cased for byte accesses and for deferred restoration after faults (`mia7_flg`, `mda7_flg`).

**Access-fault handling**
- `facc_in_*` / `facc_out_*` convert failed emulated memory accesses into a real access-error exit path.
- `restore` undoes predecrement/postincrement EA updates before handing control to `_real_access`.
- `facc_finish` rebuilds an access-error stack frame from the current FP exception frame and restores machine/FPU state first.

**Dependencies visible in this chunk**
- Memory / EA services: `_dcalc_ea`, `_dmem_read`, `_real_access`.
- FP emulation helpers: `norm`, `scale_*`, `addsub_scaler2`, `unf_res`, `unf_res4`, `ovf_res`, `res_*`.
- The whole file depends on a fixed exception-frame layout rooted at `%a6`.

**Risks / things to study carefully**
- The code is highly table-driven and encoding-sensitive; incorrect `STAG`/`DTAG` values would jump into wrong handlers.
- Exception logic is duplicated across many ops with tiny differences in thresholds (`0x3fff-...`, `0x407f`, `0x43ff`, etc.); maintenance risk is high.
- Many paths assume exact stack/register residency; any ABI/frame-layout drift would silently corrupt state.
- Boundary re-execution with `RZ` is subtle and central to IEEE-compatible underflow/overflow classification.
- `sc_mul_err` is an infinite self-branch in `bindec`; if reached, it hard-loops. That looks like a deliberate impossible-state trap or an unresolved edge case.
- Comments are useful but sometimes inverted relative to branch direction; trust the instructions more than the prose when tracing.

**Study notes**
- Read this chunk as a library of reusable patterns:
  - tag dispatch tables,
  - “scale -> execute real FPU op -> unscale”,
  - default-result generation vs EXOP generation,
  - RZ rerun for borderline classification.
- The packed-decimal code is effectively its own subsystem; `decbin`, `bindec`, and `binstr` are worth studying together.
- For understanding control flow, start with one binary op (`fdiv` or `fadd`) and one unary op (`fabs`), then compare the cloned logic in `fsglmul/fsgldiv`.
