# Research: sources/bpf-next/arch/mips/power/hibernate_asm.S

Source group: `group-000796-817565307148`
Grouped report: `Docs/researches/groups/group-000796-817565307148_research.md`

## `sources/bpf-next/arch/mips/power/hibernate_asm.S`
Purpose: low-level register save and resume image restore for MIPS hibernation. Key symbols: `swsusp_arch_suspend` saves callee-saved regs/RA/SP/GP/FP into `saved_regs`; `restore_image` copies page backup entries from `restore_pblist` then restores registers and returns 0. Dependencies: ABI offsets from `asm-offsets.h`, `saved_regs` from `cpu.c`, and generic swsusp symbols `swsusp_save` / `restore_pblist`. Integration role: critical resume path that reconstructs memory before re-entering normal C code. Risks/study notes: only saved register subset is preserved because volatile state is expected to be managed by suspend core/conventions.
