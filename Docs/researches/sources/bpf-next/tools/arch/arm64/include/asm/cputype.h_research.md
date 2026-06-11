# Research: sources/bpf-next/tools/arch/arm64/include/asm/cputype.h

Source group: `group-004413-2e6f6781ebcf`
Grouped report: `Docs/researches/groups/group-004413-2e6f6781ebcf_research.md`

## `sources/bpf-next/tools/arch/arm64/include/asm/cputype.h`
- Purpose: arm64 CPU identification/selection header for tools-side code. It defines MPIDR/MIDR bit layouts, implementor/part constants, and ready-made MIDR model IDs used to recognize cores and errata-relevant revisions.
- Important symbols and deps: `MPIDR_AFFINITY_LEVEL`, `MIDR_*` extractors, `MIDR_CPU_MODEL`, `MIDR_RANGE`/`struct midr_range`, `read_cpuid_*()` helpers, and `cpu_errata_set_target_impl()`. Non-assembler code depends on [`asm/sysreg.h`](sources/bpf-next/tools/arch/arm64/include/asm/sysreg.h).
- Integration/risk/study notes: this is central to CPU-model matching and errata gating; correctness depends on exact architectural bit encodings. The Qualcomm notes show aliasing/rebranding risk where marketed cores do not map 1:1 to unique MIDRs.
