# Research: sources/bpf-next/tools/perf/tests/shell/lib/setup_python.sh

Source group: `group-004539-607b8e830a2a`
Grouped report: `Docs/researches/groups/group-004539-607b8e830a2a_research.md`

## `sources/bpf-next/tools/perf/tests/shell/lib/setup_python.sh`
- Purpose: chooses a usable Python interpreter for shell tests.
- Important symbols/config: prefers `python3`, falls back to `python`, exports `PYTHON`, otherwise exits `2`.
- Dependencies/integration: sourced by Python-based shell tests like `jitdump-python.sh`.
- Risks/study notes: minimal but important portability shim.
