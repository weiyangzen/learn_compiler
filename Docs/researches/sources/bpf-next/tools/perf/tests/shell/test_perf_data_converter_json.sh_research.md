# Research: sources/bpf-next/tools/perf/tests/shell/test_perf_data_converter_json.sh

Source group: `group-004540-0752392816f1`
Grouped report: `Docs/researches/groups/group-004540-0752392816f1_research.md`

## `sources/bpf-next/tools/perf/tests/shell/test_perf_data_converter_json.sh`
JSON conversion test for `perf data convert --to-json`. It records a callgraph workload in file and pipe modes, converts to JSON, checks the output file is non-empty, and validates JSON parseability with Python. Dependencies are `setup_python.sh`, conversion support, and the JSON converter path. Integration role is basic tooling validation for JSON export. Risk: semantic correctness is not inspected beyond well-formed JSON.
