# Research: sources/bpf-next/tools/perf/tests/shell/lib/attr.py

Source group: `group-004539-607b8e830a2a`
Grouped report: `Docs/researches/groups/group-004539-607b8e830a2a_research.md`

## `sources/bpf-next/tools/perf/tests/shell/lib/attr.py`
- Purpose: Python harness for validating emitted perf event-attr dumps against declarative expectations.
- Important symbols/config: `Event` models attr fields and wildcard/alternation equality; `Test` loads an INI-like test file, applies arch/auxv/kernel gating, runs perf with `PERF_TEST_ATTR=<tmpdir>`, loads generated `event*` files, resolves `group_fd` relationships, and compares expected vs actual both directions.
- Dependencies/integration: driven by `attr.sh` and external test definitions; uses `configparser`, temp dirs, `os.system`, and platform probing.
- Risks/study notes: test configs can embed `auxv` expressions evaluated with `eval()`. The bidirectional comparison model is strict and useful for understanding expected attr surface.
