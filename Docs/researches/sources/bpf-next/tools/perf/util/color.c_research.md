# Research: sources/bpf-next/tools/perf/util/color.c

Source group: `group-004548-aaa4cb547993`
Grouped report: `Docs/researches/groups/group-004548-aaa4cb547993_research.md`

## `sources/bpf-next/tools/perf/util/color.c`
- Purpose: ANSI color formatting helpers with tty/pager auto-detection and percentage-based severity coloring.
- Important symbols/config: global `perf_use_color_default`; core helpers `color_vsnprintf`, `color_vfprintf`, `color_snprintf`, `color_fprintf`; policy helpers `get_percent_color`, `percent_color_*`, `value_color_snprintf`.
- Dependencies: pager detection, `isatty`, kernel `scnprintf`/`vscnprintf`, and math `fabs`.
- Integration role: common formatting backend for perf TUI/CLI output, including callchain percentage printing.
- Risks: global color state is lazily initialized and process-wide; buffer-return lengths exclude escape codes only in some paths, so callers must understand semantics; stdout vs arbitrary `FILE *` tty detection differs between snprintf and fprintf variants.
- Study notes: thresholds are simple constants from `color.h`: normal below `0.5`, green above `0.5`, red at `>= 5.0`.
