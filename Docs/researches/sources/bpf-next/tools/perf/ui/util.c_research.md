# Research: sources/bpf-next/tools/perf/ui/util.c

Source group: `group-004544-bdbcccd70aed`
Grouped report: `Docs/researches/groups/group-004544-bdbcccd70aed_research.md`

## `sources/bpf-next/tools/perf/ui/util.c`
Purpose: generic error/warning dispatch with stdio defaults and backend registration.

Important symbols/configuration: `ui__error`, `ui__warning`, `perf_error__register`, `perf_error__unregister`, default stdio handlers, and `quiet` suppression for warnings.

Dependencies/integration: GTK and TUI install their own `perf_error_ops`.

Risks: singleton backend registration means only one UI error backend can be active at a time.

Study notes: small but important glue for consistent error reporting.
