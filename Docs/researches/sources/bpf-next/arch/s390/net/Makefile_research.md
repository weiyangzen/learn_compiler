# Research: sources/bpf-next/arch/s390/net/Makefile

Source group: `group-000874-26baff038071`
Grouped report: `Docs/researches/groups/group-000874-26baff038071_research.md`

## `sources/bpf-next/arch/s390/net/Makefile`
- Purpose: build selection for s390 arch-specific networking objects.
- Important symbols/config: `obj-$(CONFIG_BPF_JIT)` builds `bpf_jit_comp.o` and `bpf_timed_may_goto.o`; `obj-$(CONFIG_HAVE_PNETID)` builds `pnet.o`.
- Dependencies/integration: ties architecture BPF JIT and PNET-ID support into Kbuild based on config.
- Risks: none in logic; only build gating.
- Study notes: `bpf_timed_may_goto.S` is coupled directly to JIT support, not a standalone generic helper.
