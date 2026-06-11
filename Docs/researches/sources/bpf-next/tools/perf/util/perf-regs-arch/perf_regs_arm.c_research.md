# Research: sources/bpf-next/tools/perf/util/perf-regs-arch/perf_regs_arm.c

Source group: `group-004557-7cae74de6851`
Grouped report: `Docs/researches/groups/group-004557-7cae74de6851_research.md`

## `sources/bpf-next/tools/perf/util/perf-regs-arch/perf_regs_arm.c`
- Purpose: ARM register backend with static full-mask support.
- Important symbols: `__perf_reg_mask_arm`, `__perf_reg_name_arm`, `__perf_reg_ip_arm`, `__perf_reg_sp_arm`.
- Dependencies/integration: maps perf ARM register enums from arch headers to human-readable names.
- Risks/study notes: no runtime probing; assumes `PERF_REGS_MASK` is valid for both user and interrupt cases.
