## `sources/bpf-next/arch/m68k/ifpsp060/src/ftest.S`
Purpose: self-test harness for the 68060 FPSP path. It builds a fixed stack-frame scratch area, runs grouped floating-point exception/emulation scenarios, snapshots integer/FPU state before and after each instruction, and compares against hardcoded expected register/control-register images.

Important symbols/configuration:
- Stack-frame layout constants (`SREGS`, `IREGS`, `IFPREGS`, `SFPREGS`, `IFPCREGS`, `SFPCREGS`, `ICCR`, `SCCR`, `TESTCTR`, `DATA`) define all saved-state buffers relative to `%a6`.
- Entry dispatch table at `TESTTOP` branches to `_060TESTS_`, `_060TESTS_unimp`, and `_060TESTS_enable`; the paired `short 0x0000` slots look like patchable callout/offset placeholders.
- Top-level runners group tests by behavior: effective-address emulation (`effadd_*`), unsupported formats (`unsupp_*`), unimplemented FP instructions (`unimp_*`), and enabled/non-maskable FP exceptions (`snan_*`, `operr_*`, `ovfl_*`, `unfl_*`, `dz_*`, `inex_*`).
- `chkregs` and `chkfpregs` validate captured machine state; `error` reports the failing case number via `TESTCTR`.
- `DEF_REGS`, `DEF_FPREGS`, and `DEF_FPCREGS` provide deterministic initial state for each case.

Dependencies:
- Externalized print callouts via `_print_str` and `_print_num`; both indirect through words near `TESTTOP-0x80`.
- Motorola 68k FPU instructions and state-transfer ops (`fmovm`, `fsin`, `ftan`, `fmovcr`, `fsgt`, `fdbgt`, `ftpgt`, exception-enabling `fpcr` writes).
- No other files are referenced directly here, but the harness assumes the surrounding FPSP runtime and exception handlers exist.

Integration role:
- This is a validation artifact for the FPSP package, not normal runtime logic.
- It verifies that software emulation/exception handling preserves integer state, FPU data registers, FP control/status registers, and condition codes exactly as expected after 68060-unimplemented or exception-triggering operations.

Risks:
- Extremely brittle to assembler syntax/encoding differences and to any ABI/layout change in saved register images.
- Hardcoded expected `fpsr/fpcr/fpiar` words make tests sensitive to even minor implementation differences.
- The harness only reports pass/fail plus a case number; debugging a mismatch requires manual correlation with labels and expected-state writes.
- `_print_*` stubs depend on relocation/patch conventions that are not documented in this file.

Study notes:
- Each test follows the same pattern: seed default state, snapshot “initial” state buffers, execute one FP op at a labeled `*_pc`, snapshot “saved” state, patch expected post-state into `IFPREGS/IFPCREGS`, then compare.
- `fmovml_*` and `fmovmx_*` cases are useful for understanding how register-mask forms and dynamic masks are expected to behave on 68060 FPSP paths.
- `TESTCTR` is the key breadcrumb for locating failures.

## `sources/bpf-next/arch/m68k/ifpsp060/src/ilsp.S`
Purpose: library-style integer support package entry layer for 68060 long integer instructions not directly implemented in hardware here: 64-bit divide, 64-bit multiply, and `cmp2` variants. The routines expose subroutine ABIs rather than trap-frame-based emulation.

Important symbols/configuration:
- Front branch table exports package entry points, then reserves future growth with `align 0x200`.
- `_060LSP__idivs64_` / `_060LSP__idivu64_` implement signed/unsigned `64/32 -> 32r:32q` division using a stack ABI:
  - inputs at `0x4(sp)` divisor, `0x8/0xc(sp)` dividend hi/lo, `0x10(sp)` result pointer.
  - results stored as remainder then quotient.
- Local frame bytes (`POSNEG`, `NDIVISOR`, `NDIVIDEND`, `DDSECOND`, `DDNORMAL`, `DDQUOTIENT`, `DIV64_CC`) hold sign and Knuth-algorithm scratch state.
- `ldclassical`, `lddknuth`, and `ldmm2` are the core division/multiply helpers; `lddknuth` is a direct multiword long division implementation.
- `_060LSP__imulu64_` / `_060LSP__imuls64_` implement 32x32->64 using four 16x16 partial products and carry propagation.
- `_060LSP__cmp2_{A,D}{b,w,l}_` normalize operands to longword form, then share `l_cmp2_cmp` to synthesize condition codes.

Dependencies:
- Pure assembly implementation; no cross-file calls are visible.
- Relies on integer/FPU-neutral calling convention, saved CC handling, and instructions like `tdivu.l`, `divu.w`, `mulu.w`, `movm`.
- Divide-by-zero intentionally replays a real `divu.w &0x0,%d0` to force an exception.

Integration role:
- This is the callable library counterpart to trap-based emulation: useful when code wants a subroutine emulation entry instead of an exception-driven path.
- Condition-code behavior is reproduced explicitly so callers can treat results like instruction emulation outputs.

Risks:
- Signed divide overflow handling is subtle; edge cases around `0x80000000` are hand-coded and easy to regress.
- The divide-by-zero path intentionally does not preserve the exact original fault PC; the comment admits OS accounting may point to the wrong place.
- `cmp2` support preserves selected incoming CC bits (`X/N/V`) and recomputes `Z/N`; consumers must match this exact convention.
- Heavy reliance on 16-bit decomposition means portability to other assemblers or slight syntax variants is low.

Study notes:
- `ldclassical` first fast-paths small divisors (`<= 0xffff`) before falling back to Knuth Algorithm D.
- Both multiply routines share the same partial-product structure; signed multiply differs only in sign normalization and two’s-complement postprocessing.
- `l_cmp2_cmp` is the compact reference for how Motorola’s `cmp2` condition codes are reconstructed from two compares.

## `sources/bpf-next/arch/m68k/ifpsp060/src/isp.S`
Purpose: full 68060 integer software package for unimplemented integer-instruction exceptions. It provides the exception entry table, OS callout stubs, exception-frame manipulation, effective-address decoding, operand fetch/store helpers, arithmetic emulation, and in-package locked `cas/cas2` core routines.

Important symbols/configuration:
- `_060ISP_TABLE` is the package’s branch-table/export surface; named offsets (`_off_chk`, `_off_divbyzero`, `_off_trace`, `_off_access`, `_off_done`, `_off_cas*`, `_off_*mem*`) drive the callout stubs.
- `_real_*`, `_imem_*`, `_dmem_*`, `_isp_done` are thin indirect trampolines through the table, letting the surrounding system supply handlers for faults, memory access, and CAS services.
- Exception-frame constants (`EXC_ISR`, `EXC_IPC`, `EXC_DREGS`, `EXC_AREGS`, `EXC_EXTWPTR`, `EXC_OPWORD`, `EXC_EXTWORD`, etc.) define a software shadow frame rooted at `%a6`.
- `SPCOND_FLG` and its bits (`mia7_flg`, `mda7_flg`, `ichk_flg`, `idbyz_flg`, `restore_flg`, `immed_flg`) track side conditions during emulation.
- `_isp_unimp` is the main dispatcher: save user-visible regs, fetch instruction words, classify the opcode, call `_mul64`, `_div64`, `_moveperipheral`, `_compandset`, `_compandset2`, or `_chk2_cmp2`, then convert the original trap frame into trace/chk/divbyzero/access-error frames when required.
- `_calc_ea` is a full EA decoder with a jump table covering `(An)`, `-(An)`, `(An)+`, displacement, indexed/memory-indirect, absolute, PC-relative, and immediate forms.
- Arithmetic helpers `_div64` and `_mul64` mirror the standalone library algorithms but operate on the saved exception-state image and set `EXC_CC`.
- CAS support splits into setup/teardown (`_compandset`, `_compandset2`, `_isp_cas_finish`, `_isp_cas2_finish`, restart/terminate helpers) and core locked sequences (`_isp_cas`, `_isp_cas2`) between `_CASLO` and `_CASHI`.

Dependencies:
- Heavy external dependency on host-supplied callouts: `_real_chk`, `_real_divbyzero`, `_real_trace`, `_real_access`, `_real_cas`, `_real_cas2`, `_real_lock_page`, `_real_unlock_page`, `_imem_read_*`, `_dmem_read_*`, `_dmem_write_*`.
- Uses privileged/control instructions and 68060-specific microarchitectural ops: `movc %sfc/%dfc/%buscr`, `plpaw`, `plpar`, `cpushl`, `movs`.
- Assumes trap-frame formats and vector-offset values for unimplemented-instruction, trace, chk, divide-by-zero, and access-error exceptions.

Integration role:
- This file is the core runtime bridge between a 68060 exception and software completion of missing integer instructions.
- It abstracts OS interaction via the table-driven stubs while keeping CPU-semantic details local: frame conversion, EA handling, condition-code synthesis, and locked CAS bus sequences.

Risks:
- Very high ABI fragility: stack-frame offsets, vector-format rewriting, and callout table offsets must match exactly.
- Access-error handling is intertwined with EA side effects; missed `isp_restore` paths would corrupt `An` for `-(An)` / `(An)+`.
- The CAS/CAS2 core depends on page locking, ATC preload, cache push, and BUSCR lock sequencing; any host/environment mismatch could break atomicity or fault behavior.
- Several comments explicitly assume `%sfc == %dfc` and that page-lock callouts make later `plpaw/plpar/movs` fault-free.
- Trace/divide-by-zero/chk frame synthesis is hand-built and easy to get wrong if surrounding stack format expectations differ.

Study notes:
- Read in layers: first `_060ISP_TABLE` and stubs, then `_isp_unimp`, then `_calc_ea`, then the per-instruction emulators, and only then the `_isp_cas*` core.
- `_calc_ea` is the main decoder/reference for addressing-mode side effects, especially `SPCOND_FLG`.
- `_isp_cas_inrange` plus `_CASLO`/`_CASHI` show that the package expects OS fault handlers to identify whether a fault happened inside its internal CAS engine.
- `_div64`/`_mul64` closely parallel `ilsp.S`, which is useful when comparing trap-based versus subroutine-based emulation paths.
