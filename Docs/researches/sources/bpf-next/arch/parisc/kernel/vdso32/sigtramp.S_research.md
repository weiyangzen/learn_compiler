# Research: sources/bpf-next/arch/parisc/kernel/vdso32/sigtramp.S

Source group: `group-000805-f0dae76e8b49`
Grouped report: `Docs/researches/groups/group-000805-f0dae76e8b49_research.md`

## `sources/bpf-next/arch/parisc/kernel/vdso32/sigtramp.S`
- Purpose/integration: 32-bit vDSO signal trampoline plus DWARF unwind metadata for GDB/unwinders to recover `mcontext` from an upward-growing PA-RISC signal frame.
- Key symbols/deps/risks/study notes: `__kernel_sigtramp_rt`, the fixed 64-byte-aligned header word `SIGFRAME_CONTEXT_REGS32`, and the `.eh_frame` CIE/FDE are tightly coupled to GDB expectations and to `signal.c`’s `in_syscall` convention via `%r25`. This is highly ABI-sensitive: the comments explicitly warn not to change the instruction sequence.
