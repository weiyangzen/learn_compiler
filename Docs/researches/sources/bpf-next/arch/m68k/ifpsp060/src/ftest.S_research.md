# Research: sources/bpf-next/arch/m68k/ifpsp060/src/ftest.S

Source group: `group-000757-c2d9047e2704`
Grouped report: `Docs/researches/groups/group-000757-c2d9047e2704_research.md`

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
