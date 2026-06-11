# Research: sources/bpf-next/tools/perf/util/perf-regs-arch/perf_regs_s390.c

Source group: `group-004557-7cae74de6851`
Grouped report: `Docs/researches/groups/group-004557-7cae74de6851_research.md`

## `sources/bpf-next/tools/perf/util/perf-regs-arch/perf_regs_s390.c`
- Purpose: s390 register backend and SDT operand parsing.
- Important symbols: `__perf_reg_mask_s390`, `__perf_reg_name_s390`, `__perf_reg_ip_s390`, `__perf_reg_sp_s390`, `__perf_sdt_arg_parse_op_s390`.
- Dependencies/integration: regex-based acceptance of `%rN` or displacement forms, with returned operand strings already suitable for uprobe use.
- Risks/study notes: regex initialization tracks partial progress with an `initialized` integer; operand support is intentionally narrow and skips many SDT forms.
