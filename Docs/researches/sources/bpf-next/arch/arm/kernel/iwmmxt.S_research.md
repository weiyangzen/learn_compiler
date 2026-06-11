# Research: sources/bpf-next/arch/arm/kernel/iwmmxt.S

Source group: `group-000695-db9b3eb7c4b0`
Grouped report: `Docs/researches/groups/group-000695-db9b3eb7c4b0_research.md`

## `sources/bpf-next/arch/arm/kernel/iwmmxt.S`
- Purpose: assembly implementation of lazy iWMMXt/Concan context switching, save/restore, signal-copy support, and ownership tracking.
- Important symbols/config: `iwmmxt_undef_handler`, `iwmmxt_task_enable`, `iwmmxt_task_disable`, `iwmmxt_task_copy`, `iwmmxt_task_restore`, `iwmmxt_task_switch`, `iwmmxt_task_release`, global owner pointer `concan_owner`.
- Dependencies: thread-info layout offsets, undefined-instruction trap path, macros from `iwmmxt.h`, kernel `memcpy`.
- Integration role: enables coprocessor access on first use, lazily spills previous owner state, and supports ptrace/signal save areas via thread-local backing storage.
- Risks: hand-written CP15/coproc sequencing, interrupt masking, and owner bookkeeping are fragile; direct save/load code assumes exact offsets and alignment.
- Study notes: ownership is by save-area address, not task pointer; undefined instruction entry backs up PC by 4 so faulting instruction can be retried.
