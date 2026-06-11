# Research: sources/bpf-next/arch/sparc/lib/ffs.S

Source group: `group-000894-3a127dde5018`
Grouped report: `Docs/researches/groups/group-000894-3a127dde5018_research.md`

## `sources/bpf-next/arch/sparc/lib/ffs.S`
Implements `ffs` and `__ffs`, with a pure-software bit-search path and an alternative patch section `.popc_6insn_patch` that can replace both with `popc`-based sequences. The software path progressively narrows 64→32→16→8→4→2→1 bits using conditional move-on-zero instructions. Integration role is generic bit-scan support; risk is patch-section coordination rather than core logic.
