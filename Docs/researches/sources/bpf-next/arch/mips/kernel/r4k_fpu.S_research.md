# Research: sources/bpf-next/arch/mips/kernel/r4k_fpu.S

Source group: `group-000788-21ca154bfbf9`
Grouped report: `Docs/researches/groups/group-000788-21ca154bfbf9_research.md`

## `sources/bpf-next/arch/mips/kernel/r4k_fpu.S`
Purpose: R4k-and-later FP/MSA save/restore assembly, including signal-context transfer and per-vector-register helpers.

Important symbols/configuration: `_save_fp/_restore_fp`, `_save_msa/_restore_msa`, `_init_msa_upper`, `_save_fp_context/_restore_fp_context`, MSA word-register readers/writers, `_save_msa_all_upper/_restore_msa_all_upper`, `EX` exception macro. Behavior changes for `CONFIG_64BIT`, `CONFIG_CPU_MIPSR2/R5/R6`, `CONFIG_CPU_HAS_MSA`.

Dependencies/integration: Tied to FPU/MSA thread context format, signal handling, and architecture FR mode rules (odd FP register handling differs when FR=0).

Risks: Mixed FR/32-bit/64-bit handling is subtle; exception-table coverage around user accesses is required; MSA upper-half save/restore depends on endian and word width.

Study notes: The split between even-register always-save and conditional odd-register save is key for understanding MIPS FP ABI modes.
