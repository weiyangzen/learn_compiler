# Research: sources/bpf-next/tools/perf/util/color.h

Source group: `group-004548-aaa4cb547993`
Grouped report: `Docs/researches/groups/group-004548-aaa4cb547993_research.md`

## `sources/bpf-next/tools/perf/util/color.h`
- Purpose: public color constants and formatter prototypes.
- Important symbols/config: ANSI escape macros, `COLOR_MAXLEN`, thresholds `MIN_GREEN`/`MIN_RED`, exported `perf_use_color_default`.
- Dependencies: stdio/stdarg and compiler attributes.
- Integration role: shared formatting contract across perf output code.
- Risks: hardcoded ANSI sequences assume terminal support; policy toggling lives elsewhere.
- Study notes: `perf_config_colorbool` is declared here but implemented in `color_config.c`.
