# Research: sources/bpf-next/arch/arm64/kernel/asm-offsets.c

Source group: `group-000730-1c1cc0b1c6aa`
Grouped report: `Docs/researches/groups/group-000730-1c1cc0b1c6aa_research.md`

## `sources/bpf-next/arch/arm64/kernel/asm-offsets.c`
Purpose: build-time generator for numeric offsets/constants consumed by arm64 assembly.

Important symbols/configuration: `DEFINE()` emissions for task/thread fields, `pt_regs`, ftrace regs, KVM contexts, suspend data, SMCCC structs, trampoline alias, ptrauth keys, kexec fields, and various feature constants.

Dependencies/integration: includes many core headers solely to compute `offsetof()`/`sizeof()` values; output feeds generated asm-offset headers.

Risks/study notes: any C struct layout change affecting assembly paths must be reflected here. This file is a C-to-assembly ABI generator.
