# Research: sources/bpf-next/tools/perf/tests/shell/lib/perf_json_output_lint.py

Source group: `group-004539-607b8e830a2a`
Grouped report: `Docs/researches/groups/group-004539-607b8e830a2a_research.md`

## `sources/bpf-next/tools/perf/tests/shell/lib/perf_json_output_lint.py`
- Purpose: lints `perf stat -j` style JSON output against a key/type schema.
- Important symbols/config: command-line flags select expected field-count modes; `check_json_output()` validates keys like `counter-value`, `event-runtime`, `metric-threshold`, and basic numeric/string domains.
- Dependencies/integration: consumes JSON-lines input from perf commands and acts as a schema test.
- Risks/study notes: field-count logic contains explicit exceptions for metrics and thresholds, so it is more permissive than a strict schema validator.
