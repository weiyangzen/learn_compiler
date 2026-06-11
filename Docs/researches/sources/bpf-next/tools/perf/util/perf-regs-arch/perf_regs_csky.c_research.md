# Research: sources/bpf-next/tools/perf/util/perf-regs-arch/perf_regs_csky.c

Source group: `group-004557-7cae74de6851`
Grouped report: `Docs/researches/groups/group-004557-7cae74de6851_research.md`

## `sources/bpf-next/tools/perf/util/perf-regs-arch/perf_regs_csky.c`
- Purpose: C-SKY register backend with ABI-sensitive naming.
- Important symbols: `__perf_reg_mask_csky`, `__perf_reg_name_csky`, `__perf_reg_ip_csky`, `__perf_reg_sp_csky`.
- Dependencies/integration: includes C-SKY arch register enums and checks ELF `e_flags` to suppress V2-incompatible extended registers.
- Risks/study notes: behavior depends on ELF ABI flags, unlike most backends; invalid `e_flags` handling would mislabel or overexpose registers.
