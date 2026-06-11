# Research: sources/bpf-next/arch/mips/kernel/signal-common.h

Source group: `group-000788-21ca154bfbf9`
Grouped report: `Docs/researches/groups/group-000788-21ca154bfbf9_research.md`

## `sources/bpf-next/arch/mips/kernel/signal-common.h`
Purpose: Shared declarations/macros for MIPS signal-frame setup/restore and FP/MSA context transfers.

Important symbols/configuration: `get_sigframe`, `fpcsr_pending`, `_save_fp_context/_restore_fp_context`, `_save_msa_all_upper/_restore_msa_all_upper`, `setup_sigcontext`, `restore_sigcontext`, `lock_fpu_owner/unlock_fpu_owner`.

Dependencies/integration: Used by signal delivery/return code; coordinates with the assembly FP/MSA context routines in `r2300_fpu.S` and `r4k_fpu.S`.

Risks: Lock macros disable both preemption and page faults to preserve FPU ownership semantics; misuse would be easy in signal code.

Study notes: Thin but important contract header between C signal code and assembly context-move routines.
