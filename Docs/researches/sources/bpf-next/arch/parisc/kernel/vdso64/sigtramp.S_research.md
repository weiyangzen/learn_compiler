# Research: sources/bpf-next/arch/parisc/kernel/vdso64/sigtramp.S

Source group: `group-000805-f0dae76e8b49`
Grouped report: `Docs/researches/groups/group-000805-f0dae76e8b49_research.md`

## `sources/bpf-next/arch/parisc/kernel/vdso64/sigtramp.S`
- Purpose/integration: 64-bit vDSO signal trampoline and unwind metadata, analogous to the 32-bit version but with 64-bit frame sizing, register numbering, and data-alignment factors.
- Key symbols/deps/risks/study notes: `__kernel_sigtramp_rt`, `SIGFRAME_CONTEXT_REGS`, and the `.eh_frame` encoding are tightly coupled to GDB, unwinding, and `signal.c`’s rt-sigreturn path. Like the 32-bit version, the instruction sequence and alignment are ABI-critical and intentionally rigid.
