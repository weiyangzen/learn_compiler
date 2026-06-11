# Research: sources/bpf-next/arch/arm64/include/asm/cpufeature.h

Source group: `group-000727-8a5d3c44d6c5`
Grouped report: `Docs/researches/groups/group-000727-8a5d3c44d6c5_research.md`

## `sources/bpf-next/arch/arm64/include/asm/cpufeature.h`
Purpose: main arm64 CPU feature framework: register field metadata, capability descriptors, sanitized register access, overrides, and many inline feature queries. Key symbols: `arm64_ftr_bits`, `arm64_ftr_reg`, `arm64_cpu_capabilities`, capability scope/type flags, `cpus_have_cap()`, `cpus_have_final_*()`, `read_sanitised_ftr_reg()`, many `system_supports_*()` helpers. Depends on alternatives, CPUID/sysreg definitions, cpucap plumbing, and late/boot capability finalization; integrates with almost every subsystem that gates behavior on architectural features or errata. Risks/study: calling `cpus_have_final_*()` before finalization BUGs by design, and the scope/conflict model is central to understanding heterogeneous CPU safety.
