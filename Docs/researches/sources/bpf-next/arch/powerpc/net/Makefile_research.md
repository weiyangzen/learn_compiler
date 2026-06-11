# Research: sources/bpf-next/arch/powerpc/net/Makefile

Source group: `group-000837-0ea76ff4b244`
Grouped report: `Docs/researches/groups/group-000837-0ea76ff4b244_research.md`

## `sources/bpf-next/arch/powerpc/net/Makefile`
Arch-specific network build manifest. It only builds PPC BPF JIT objects when `CONFIG_BPF_JIT` is enabled, selecting both the common file and a word-size-specific companion via `bpf_jit_comp$(BITS).o`.

This is the integration point that pulls the PowerPC eBPF JIT into the architecture build.
