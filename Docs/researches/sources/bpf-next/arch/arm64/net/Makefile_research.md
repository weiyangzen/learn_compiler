# Research: sources/bpf-next/arch/arm64/net/Makefile

Source group: `group-000743-32f37d6acb95`
Grouped report: `Docs/researches/groups/group-000743-32f37d6acb95_research.md`

## `sources/bpf-next/arch/arm64/net/Makefile`
- Purpose: build manifest for arm64 networking-side objects in this subset.
- Important symbols/config: `obj-$(CONFIG_BPF_JIT) += bpf_jit_comp.o bpf_timed_may_goto.o`.
- Dependencies/integration: the entire directory contribution is conditional on `CONFIG_BPF_JIT`; this is the linkage point that pulls in the arm64 BPF JIT and related support object.
- Risks/study notes: no logic here, but it establishes that `bpf_jit.h` belongs to the JIT/compiler path rather than generic networking code.
