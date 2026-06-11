# Research: sources/bpf-next/tools/perf/util/perf-regs-arch/perf_regs_x86.c

Source group: `group-004557-7cae74de6851`
Grouped report: `Docs/researches/groups/group-004557-7cae74de6851_research.md`

## `sources/bpf-next/tools/perf/util/perf-regs-arch/perf_regs_x86.c`
- Purpose: x86/x86_64 register backend, SDT operand rewriting, and extended-register sampling detection.
- Important symbols: `__perf_sdt_arg_parse_op_x86`, `__perf_reg_mask_x86`, `__perf_reg_name_x86`, `__perf_reg_ip_x86`, `__perf_reg_sp_x86`, plus the `sdt_reg_tbl` renaming table.
- Dependencies/integration: regex parsing rewrites gas register names into uprobe-accepted names; hybrid/core PMU count affects extended-mask probing; runtime `perf_event_open` decides whether XMM regs can be sampled on interrupts.
- Risks/study notes: unsupported scaled/indexed/immediate operands are silently skipped; x86 register renaming is table-driven and incomplete by design for unsupported forms.
