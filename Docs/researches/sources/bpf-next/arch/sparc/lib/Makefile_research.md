# Research: sources/bpf-next/arch/sparc/lib/Makefile

Source group: `group-000894-3a127dde5018`
Grouped report: `Docs/researches/groups/group-000894-3a127dde5018_research.md`

## `sources/bpf-next/arch/sparc/lib/Makefile`
Build manifest for this library subtree. Important configuration is the split between `CONFIG_SPARC32` and `CONFIG_SPARC64`, plus inclusion of every variant family (`U1`, `U3`, `NG`, `NG2`, `NG4`, `M7`, `GEN`) and patch objects, with `Memcpy_utils.o` present only for sparc64. Integration role: it shows which templates are actually linked together and which helper objects must exist for exception/fixup labels.
