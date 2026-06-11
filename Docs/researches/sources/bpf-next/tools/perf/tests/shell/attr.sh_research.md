# Research: sources/bpf-next/tools/perf/tests/shell/attr.sh

Source group: `group-004539-607b8e830a2a`
Grouped report: `Docs/researches/groups/group-004539-607b8e830a2a_research.md`

## `sources/bpf-next/tools/perf/tests/shell/attr.sh`
- Purpose: wrapper script for the perf attribute expectation framework.
- Important symbols/config: resolves `perf` path and runs `python .../lib/attr.py -d .../attr -v -p "$perf_path"`.
- Dependencies/integration: delegates all real logic to `lib/attr.py` and the attr test directory.
- Risks/study notes: this script is only orchestration; failures usually come from the Python harness or missing expectation files.
