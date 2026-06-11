# Research: sources/bpf-next/tools/perf/util/parse-regs-options.c

Source group: `group-004557-7cae74de6851`
Grouped report: `Docs/researches/groups/group-004557-7cae74de6851_research.md`

## `sources/bpf-next/tools/perf/util/parse-regs-options.c`
- Purpose: parses user or interrupt register-selection option strings into register masks.
- Important symbols: `parse_user_regs`, `parse_intr_regs`, internal `__parse_regs`, `list_perf_regs`, `name_to_perf_reg_mask`.
- Dependencies/integration: depends on `perf_user_reg_mask`, `perf_intr_reg_mask`, and `perf_reg_name` from the architecture dispatch layer.
- Risks/study notes: supports `?` help output and rejects repeated option use; names are matched case-insensitively but only against the current host arch’s exported register mask.
