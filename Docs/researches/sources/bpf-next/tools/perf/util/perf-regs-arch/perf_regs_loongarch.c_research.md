# Research: sources/bpf-next/tools/perf/util/perf-regs-arch/perf_regs_loongarch.c

Source group: `group-004557-7cae74de6851`
Grouped report: `Docs/researches/groups/group-004557-7cae74de6851_research.md`

## `sources/bpf-next/tools/perf/util/perf-regs-arch/perf_regs_loongarch.c`
- Purpose: LoongArch register backend.
- Important symbols: `__perf_reg_mask_loongarch`, `__perf_reg_name_loongarch`, `__perf_reg_ip_loongarch`, `__perf_reg_sp_loongarch`.
- Dependencies/integration: pure enum-to-name mapping from LoongArch perf register definitions.
- Risks/study notes: names use mixed formatting (`PC`, `%rN`), so consumers should not assume a uniform style across architectures.
