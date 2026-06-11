# Research: sources/bpf-next/arch/mips/kernel/cpu-r3k-probe.c

Source group: `group-000786-6ece70396f32`
Grouped report: `Docs/researches/groups/group-000786-6ece70396f32_research.md`

## `sources/bpf-next/arch/mips/kernel/cpu-r3k-probe.c`
- Purpose: reduced CPU probing path for R2000/R3000 configurations.
- Important symbols: `cpu_probe`, `cpu_report`, `cpu_has_confreg`.
- Dependencies/integration: much simpler than `cpu-probe.c`; only legacy PRID decoding, FPU presence, TLB size, and exception-space reservation are handled.
- Risks/study notes: separate file exists because R3K lacks later config-register model; consumers must not assume features available in the generic probe path.
