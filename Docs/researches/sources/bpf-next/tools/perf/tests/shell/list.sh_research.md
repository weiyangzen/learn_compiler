# Research: sources/bpf-next/tools/perf/tests/shell/list.sh

Source group: `group-004540-0752392816f1`
Grouped report: `Docs/researches/groups/group-004540-0752392816f1_research.md`

## `sources/bpf-next/tools/perf/tests/shell/list.sh`
Single-purpose regression test for `perf list -j`. It sources `lib/setup_python.sh`, writes JSON to a temp file, validates with `$PYTHON -m json.tool`, and cleans up via traps. Dependencies are `perf list`, Python JSON tooling, and temp-file creation. Integration role is smoke coverage for JSON-emitting list output rather than semantic validation. Risk is low; main study point is the repo’s common shell pattern for temp files, `set -e`, and trap-based cleanup.
