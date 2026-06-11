# Research: sources/bpf-next/tools/perf/tests/shell/stat+json_output.sh

Source group: `group-004540-0752392816f1`
Grouped report: `Docs/researches/groups/group-004540-0752392816f1_research.md`

## `sources/bpf-next/tools/perf/tests/shell/stat+json_output.sh`
JSON-structure linter for `perf stat -j` in multiple modes. It sources `setup_python.sh`, uses `lib/perf_json_output_lint.py` for validation, duplicates much of the shared-mode logic from `stat_output.sh`, and gates topology-dependent modes with `check_for_topology`. Dependencies are Python, the linter script, `perf stat -j`, permission checks, and sysfs topology. Integration role is semantic shape validation for JSON output rather than raw text matching. Risk: some modes validate via pipe-to-stdin while others validate file output, so failure modes differ slightly.
