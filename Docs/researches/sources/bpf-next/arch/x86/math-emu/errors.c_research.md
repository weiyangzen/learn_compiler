# Research: sources/bpf-next/arch/x86/math-emu/errors.c

Source group: `group-000947-f72227e40573`
Grouped report: `Docs/researches/groups/group-000947-f72227e40573_research.md`

## `sources/bpf-next/arch/x86/math-emu/errors.c`
- Purpose: Central exception handling, diagnostics, NaN handling, stack-fault helpers, and masked/unmasked response logic for the emulator.
- Important symbols: `FPU_exception()`, `FPU_illegal()`, `FPU_printall()`, `real_1op_NaN()`, `real_2op_NaN()`, `arith_invalid()`, `FPU_divide_by_zero()`, precision/underflow/overflow helpers, stack overflow/underflow helpers.
- Dependencies/integration: Uses global emulator state from `fpu_system.h`, constants from `exception.h`, `control_w.h`, `status_w.h`, and constant registers like `CONST_QNaN`.
- Risks/study notes: Exception delivery updates both status bits and architectural signal behavior. The file openly warns that user-memory access can interleave with emulator-global state changes, which is a key study constraint.
