# Research: sources/bpf-next/tools/perf/builtin-version.c

Source group: `group-004446-da14f08ab823`
Grouped report: `Docs/researches/groups/group-004446-da14f08ab823_research.md`

## `sources/bpf-next/tools/perf/builtin-version.c`
Purpose: implements `perf version`.

Important symbols/configuration:
- `struct version { bool build_options; }` stores the only local option.
- `version_options[]` adds `--build-options`.
- `library_status()` iterates `supported_features[]` and prints feature availability.

Dependencies:
- `builtin.h` for the command prototype and `supported_features`.
- `util/header.h` for `perf_version_string`.
- `util/debug.h` for global `verbose`.
- parse-options framework from `subcmd`.

Integration role:
- `cmd_version()` is a builtin dispatched by `perf.c`.
- Always prints version string; prints build-feature matrix if `--build-options` or `verbose > 0`.

Risks:
- Minimal; behavior depends on correctness of global `supported_features[]` population elsewhere.

Study notes:
- Good reference for the smallest builtin command pattern in this tree.
