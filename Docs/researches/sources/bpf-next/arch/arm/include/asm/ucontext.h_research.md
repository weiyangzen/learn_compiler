# Research: sources/bpf-next/arch/arm/include/asm/ucontext.h

Source group: `group-000693-c8ce0745b543`
Grouped report: `Docs/researches/groups/group-000693-c8ce0745b543_research.md`

## `sources/bpf-next/arch/arm/include/asm/ucontext.h`
Purpose: ARM userspace signal/ucontext ABI, including coprocessor save areas. Key symbols/config: `struct ucontext`, `uc_regspace`, magic IDs like `DUMMY_MAGIC`, `IWMMXT_MAGIC`, `VFP_MAGIC`, per-coprocessor signal-frame structs, and `struct aux_sigframe`. Dependencies/integration: used in signal delivery/return and ptrace-compatible FP/VFP state save/restore. Risks/study notes: comments make clear these magic values and layouts are userspace ABI and must stay stable.
