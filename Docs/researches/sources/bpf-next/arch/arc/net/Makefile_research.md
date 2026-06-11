# Research: sources/bpf-next/arch/arc/net/Makefile

Source group: `group-000683-c8ad286fa701`
Grouped report: `Docs/researches/groups/group-000683-c8ad286fa701_research.md`

## `sources/bpf-next/arch/arc/net/Makefile`
Purpose: build gate for ARC eBPF JIT. It only adds `bpf_jit_core.o` and `bpf_jit_arcv2.o` when both `CONFIG_ISA_ARCV2` and `CONFIG_BPF_JIT` are enabled. Integration role: confirms this JIT backend is ARCv2-only in this tree subset. Study note: there is no ARC700 backend here; any JIT logic described below assumes ARCv2 ISA.
