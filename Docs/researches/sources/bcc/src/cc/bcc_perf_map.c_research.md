# Research: sources/bcc/src/cc/bcc_perf_map.c

Source group: `group-000071-c071ea93fe0d`
Grouped report: `Docs/researches/groups/group-000071-c071ea93fe0d_research.md`

## `sources/bcc/src/cc/bcc_perf_map.c`
Utilities for JVM/perf-map style symbol files. It detects `.map` files, derives namespace-aware `/tmp/perf-<nstgid>.map` paths via `/proc/<pid>/root`, reads `Tgid`/`NStgid`, and iterates symbol lines as `begin len name`. Dependencies are `/proc`, file readability, and the perf-map line format. Integration role is fallback symbol resolution for managed runtimes or JITs when ELF symbols are insufficient.
