# Research: sources/bpf-next/tools/perf/util/evswitch.h

Source group: `group-004552-3822d00cc400`
Grouped report: `Docs/researches/groups/group-004552-3822d00cc400_research.md`

## `sources/bpf-next/tools/perf/util/evswitch.h`
- Purpose: public definition of the event-switch filter state plus CLI option macro.
- Important symbols/config:
  - `struct evswitch` stores resolved `on/off` evsels, original names, current discard mode, and whether to show boundary events.
  - `OPTS_EVSWITCH` injects three CLI options: `--switch-on`, `--switch-off`, `--show-on-off-events`.
- Dependencies: parse-options style macros are assumed from surrounding perf CLI code.
- Integration role: header-only interface for commands that expose this gating feature.
- Risks:
  - Macro assumes option parser context and can silently couple this header to perf’s option infrastructure.
- Study notes:
  - Useful as the configuration surface; behavior lives entirely in `evswitch.c`.
