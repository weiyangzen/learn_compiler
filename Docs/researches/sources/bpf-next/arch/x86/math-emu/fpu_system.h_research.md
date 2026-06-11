# Research: sources/bpf-next/arch/x86/math-emu/fpu_system.h

Source group: `group-000947-f72227e40573`
Grouped report: `Docs/researches/groups/group-000947-f72227e40573_research.md`

## `sources/bpf-next/arch/x86/math-emu/fpu_system.h`
- Purpose: System-facing glue between the emulator and kernel task/FPU/descriptor state.
- Important symbols: descriptor helpers (`FPU_get_ldt_descriptor`, `seg_get_*`, `seg_*` predicates), aliases into `current` task soft-fpu state (`FPU_EIP`, `partial_status`, `top`, etc.), and safe user-access macros like `FPU_get_user`.
- Dependencies/integration: Pulls in scheduler/MM/descriptor headers and defines the subsystem’s direct view of kernel task state.
- Risks/study notes: Many macros are side-effectful and abort on usercopy failure. Segment-limit checks and descriptor interpretation are centralized here and matter for all protected-mode addressing.
