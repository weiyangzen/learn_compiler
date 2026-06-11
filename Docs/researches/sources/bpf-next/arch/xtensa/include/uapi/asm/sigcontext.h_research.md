# Research: sources/bpf-next/arch/xtensa/include/uapi/asm/sigcontext.h

Source group: `group-000957-c4f1b662165f`
Grouped report: `Docs/researches/groups/group-000957-c4f1b662165f_research.md`

## `sources/bpf-next/arch/xtensa/include/uapi/asm/sigcontext.h`
Purpose: UAPI signal context frame layout. Key symbols: scalar regs, `sc_a[16]`, `sc_xtregs`. Integration role: signal delivery/restore and libc trampolines consume this format. Risks/study notes: direct user ABI.
