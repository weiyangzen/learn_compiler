# Research: sources/bpf-next/arch/riscv/kernel/probes/rethook.h

Source group: `group-000858-9abff3e8fb08`
Grouped report: `Docs/researches/groups/group-000858-9abff3e8fb08_research.md`

## `sources/bpf-next/arch/riscv/kernel/probes/rethook.h`
- Purpose: declarations for the RISC-V rethook trampoline helpers.
- Important symbols: `arch_rethook_trampoline_callback()`, `arch_rethook_prepare()`.
- Dependencies: pt_regs/rethook types from includers.
- Integration role: shared interface between C and assembly trampoline pieces.
- Risks: none local.
- Study notes: minimal header.
