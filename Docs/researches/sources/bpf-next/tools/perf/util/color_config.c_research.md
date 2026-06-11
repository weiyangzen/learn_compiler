# Research: sources/bpf-next/tools/perf/util/color_config.c

Source group: `group-004548-aaa4cb547993`
Grouped report: `Docs/researches/groups/group-004548-aaa4cb547993_research.md`

## `sources/bpf-next/tools/perf/util/color_config.c`
- Purpose: parses color-related config values into an enable/disable/auto decision.
- Important symbols/config: `perf_config_colorbool`.
- Dependencies: `perf_config_bool`, pager detection, `isatty`, `TERM`, and case-insensitive string comparisons.
- Integration role: config parser used by broader perf configuration handling.
- Risks: only rejects `TERM=dumb`; other limited terminals still count as color-capable; missing/true values default to auto rather than unconditional enable.
- Study notes: `stdout_is_tty` can be supplied by callers to avoid repeated `isatty(1)` checks.
