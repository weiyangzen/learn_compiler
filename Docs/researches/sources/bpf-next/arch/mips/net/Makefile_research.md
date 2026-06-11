# Research: sources/bpf-next/arch/mips/net/Makefile

Source group: `group-000794-8bf78340021e`
Grouped report: `Docs/researches/groups/group-000794-8bf78340021e_research.md`

## `sources/bpf-next/arch/mips/net/Makefile`
- Purpose: build selection for MIPS eBPF JIT objects.
- Important symbols/config: always builds `bpf_jit_comp.o` when `CONFIG_BPF_JIT`; adds `bpf_jit_comp32.o` on 32-bit kernels else `bpf_jit_comp64.o`.
- Dependencies/integration: shows the JIT is split into shared logic plus ABI-width-specific backends.
- Risks/study notes: width choice is compile-time, not runtime.
