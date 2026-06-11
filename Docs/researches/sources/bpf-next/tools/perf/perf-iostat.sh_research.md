# Research: sources/bpf-next/tools/perf/perf-iostat.sh

Source group: `group-004446-da14f08ab823`
Grouped report: `Docs/researches/groups/group-004446-da14f08ab823_research.md`

## `sources/bpf-next/tools/perf/perf-iostat.sh`
Purpose: thin wrapper that maps `perf iostat ...` into `perf stat --iostat...`.

Important symbols/configuration:
- Chooses delimiter `=` or space depending on whether the first argument looks like `list` or a PCI-style identifier regex.

Dependencies:
- External `perf stat`.

Integration role:
- Dispatched as external `perf-iostat` command from `perf.c`.

Risks:
- Very small but argument parsing is heuristic; odd first arguments may get the wrong delimiter.

Study notes:
- Pure compatibility/UI shim, not analysis logic.
