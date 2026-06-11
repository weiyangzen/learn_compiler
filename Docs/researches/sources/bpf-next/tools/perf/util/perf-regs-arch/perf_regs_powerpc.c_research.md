# Research: sources/bpf-next/tools/perf/util/perf-regs-arch/perf_regs_powerpc.c

Source group: `group-004557-7cae74de6851`
Grouped report: `Docs/researches/groups/group-004557-7cae74de6851_research.md`

## `sources/bpf-next/tools/perf/util/perf-regs-arch/perf_regs_powerpc.c`
- Purpose: PowerPC register backend, SDT operand rewriting, and interrupt extended-register probing for PMU-specific registers.
- Important symbols: `__perf_sdt_arg_parse_op_powerpc`, `__perf_reg_mask_powerpc`, `__perf_reg_name_powerpc`, `__perf_reg_ip_powerpc`, `__perf_reg_sp_powerpc`.
- Dependencies/integration: regex-based SDT parsing, POWER PVR inspection via `mfspr`, platform-specific PMU masks, and runtime `perf_event_open` probing for interrupt register sampling.
- Risks/study notes: conditional compilation around `__powerpc64__ && __powerpc__` changes mask behavior; supported PVR values are hardcoded to POWER9/10/11 paths.
