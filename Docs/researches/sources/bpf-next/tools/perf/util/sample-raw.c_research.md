# Research: sources/bpf-next/tools/perf/util/sample-raw.c

Source group: `group-004559-97d2c7a5bfa4`
Grouped report: `Docs/researches/groups/group-004559-97d2c7a5bfa4_research.md`

## `sources/bpf-next/tools/perf/util/sample-raw.c`
- Purpose: chooses architecture-specific raw-sample interpreter for an `evlist` based on `perf_env`.
- Important symbols: `evlist__init_trace_event_sample_raw()`.
- Dependencies/config: checks `perf_env__arch()`, `perf_env__cpuid()`, AMD IBS presence, and installs function pointers on `evlist`.
- Integration role: dispatch layer between generic perf session/env setup and platform-specific raw sample printers.
- Risks: selection is string-based and narrow; unsupported architectures simply leave the callback unset.
- Study notes: current visible specializations are s390 and AMD IBS-on-x86.
