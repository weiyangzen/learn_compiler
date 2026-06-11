# Research: sources/bpf-next/tools/perf/util/perf-regs-arch/perf_regs_mips.c

Source group: `group-004557-7cae74de6851`
Grouped report: `Docs/researches/groups/group-004557-7cae74de6851_research.md`

## `sources/bpf-next/tools/perf/util/perf-regs-arch/perf_regs_mips.c`
- Purpose: MIPS register backend.
- Important symbols: `__perf_reg_mask_mips`, `__perf_reg_name_mips`, `__perf_reg_ip_mips`, `__perf_reg_sp_mips`.
- Dependencies/integration: direct mapping from MIPS perf register enums.
- Risks/study notes: exposes only a subset of MIPS GPRs present in the enum list; unknown IDs return `NULL` for higher-level fallback logging.
