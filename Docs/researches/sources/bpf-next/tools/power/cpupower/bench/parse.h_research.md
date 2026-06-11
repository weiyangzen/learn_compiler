# Research: sources/bpf-next/tools/power/cpupower/bench/parse.h

Source group: `group-004564-939cbf174f10`
Grouped report: `Docs/researches/groups/group-004564-939cbf174f10_research.md`

## `sources/bpf-next/tools/power/cpupower/bench/parse.h`
Purpose: data model and parser API for the benchmark.

Important symbols/configuration: `struct config` holds timing parameters, CPU, governor, priority enum, verbosity, and `FILE *output`; public helpers are `string_to_prio()`, `prepare_output()`, `prepare_config()`, `prepare_default_config()`.

Dependencies: implicitly requires `FILE` and scheduler-priority semantics from consumers.

Integration role: shared schema between CLI, parser, benchmark logic, and system-prep code.

Risks/study notes: `output_filename` is documented but not populated in the visible implementation; `governor[15]` is small and easy to truncate.
