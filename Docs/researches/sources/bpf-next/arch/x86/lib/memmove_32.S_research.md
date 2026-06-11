# Research: sources/bpf-next/arch/x86/lib/memmove_32.S

Source group: `group-000946-0ab96f77daf1`
Grouped report: `Docs/researches/groups/group-000946-0ab96f77daf1_research.md`

## `sources/bpf-next/arch/x86/lib/memmove_32.S`
32-bit `memmove` implementation using register-parameter calling convention, saving all callee-saved registers and handling overlap explicitly. It selects forward/backward copy modes, optionally uses `rep movsl` for large aligned cases, and otherwise copies in 16/8/4/2/1-byte chunks. Integration role is the out-of-line memmove backend. Study note: comments explain the `-mregparm=3` ABI, which is essential for reading the register assignments.
