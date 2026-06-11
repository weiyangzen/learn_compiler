# Research: sources/bpf-next/arch/sparc/lib/hweight.S

Source group: `group-000894-3a127dde5018`
Grouped report: `Docs/researches/groups/group-000894-3a127dde5018_research.md`

## `sources/bpf-next/arch/sparc/lib/hweight.S`
Exports `__arch_hweight8/16/32/64` as indirections to software helpers like `__sw_hweight32`, with optional replacement sequences in `.popc_3insn_patch`. Important integration detail is that the default ABI is a callable function, but the patch sections can turn them into direct `popc`-based implementations at boot/runtime. Risk is again patch orchestration, not the visible software stub.
