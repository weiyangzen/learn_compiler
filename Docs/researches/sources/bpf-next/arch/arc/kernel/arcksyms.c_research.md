# Research: sources/bpf-next/arch/arc/kernel/arcksyms.c

Source group: `group-000682-89e8886bfc52`
Grouped report: `Docs/researches/groups/group-000682-89e8886bfc52_research.md`

## `sources/bpf-next/arch/arc/kernel/arcksyms.c`
This file exports ARC-needed symbols that are not naturally exported from their defining sources, especially libgcc helper routines like `__ashldi3`, `__divdf3`, `__udivdi3`, plus optimized asm libc-style routines such as `memset`, `memcpy`, and `strlen`. Purpose is module linkage support. Dependencies are the toolchain-generated helper symbols and the architecture string/memory routines from `arch/arc/lib`. Risk: symbol set is tightly coupled to compiler codegen expectations; missing or stale exports would break module loading/runtime.
