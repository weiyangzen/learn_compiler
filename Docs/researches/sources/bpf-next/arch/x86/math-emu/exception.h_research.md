# Research: sources/bpf-next/arch/x86/math-emu/exception.h

Source group: `group-000947-f72227e40573`
Grouped report: `Docs/researches/groups/group-000947-f72227e40573_research.md`

## `sources/bpf-next/arch/x86/math-emu/exception.h`
- Purpose: Defines emulator exception bit values and the `EXCEPTION()` dispatch macro.
- Important symbols: `EX_INTERNAL`, `EX_StackOver`, `EX_StackUnder`, `EX_Precision`, `EX_Underflow`, `EX_Overflow`, `EX_ZeroDiv`, `EX_Denormal`, `EX_Invalid`, `PRECISION_LOST_*`.
- Dependencies/integration: Shared by both C and assembly; includes `fpu_emu.h` when needed to pick up `SW_C1`.
- Risks/study notes: `EX_INTERNAL` doubles as a namespace for subsystem self-check codes, and those codes are decoded in `errors.c`. The macro layer is thin; most policy lives in `FPU_exception()`.
