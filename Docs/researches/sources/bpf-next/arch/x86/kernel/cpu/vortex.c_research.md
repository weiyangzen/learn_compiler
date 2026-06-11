# Research: sources/bpf-next/arch/x86/kernel/cpu/vortex.c

Source group: `group-000928-e4c6973b5936`
Grouped report: `Docs/researches/groups/group-000928-e4c6973b5936_research.md`

## `sources/bpf-next/arch/x86/kernel/cpu/vortex.c`
Registers Vortex86 CPUs and legacy model names. The main data is `vortex_cpu_dev`, with family/model mapping for `Vortex86DX`, `Vortex86MX`, and fallback naming for `Vortex86EX`. Dependencies are limited to CPU registration structures. Integration role is CPU naming/identification; risk is low, though the comment notes model-ID ambiguity between `Vortex86EX` and `Vortex86EX2`. Study note: product-name CPUID support decides whether the fallback legacy name is used.
