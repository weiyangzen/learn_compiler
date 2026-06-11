# Research: sources/bpf-next/tools/perf/tests/shell/data_type_profiling.sh

Source group: `group-004539-607b8e830a2a`
Grouped report: `Docs/researches/groups/group-004539-607b8e830a2a_research.md`

## `sources/bpf-next/tools/perf/tests/shell/data_type_profiling.sh`
- Purpose: tests code/data type annotation surfaced by `perf annotate --code-with-type`.
- Important symbols/config: records memory profiles for Rust workload `code_with_type` and C workload `datasym`, then checks annotated output for `# data-type: struct Buf` / `struct buf` in file and pipe modes.
- Dependencies/integration: requires `perf mem`, `perf annotate`, and optionally `perf check feature -q rust`.
- Risks/study notes: output strings are tied to workload source/type names, so workload-side renames will break it.
