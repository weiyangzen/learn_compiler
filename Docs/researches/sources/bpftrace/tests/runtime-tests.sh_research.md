# Research: sources/bpftrace/tests/runtime-tests.sh

Source group: `group-004701-116c874f99d4`
Grouped report: `Docs/researches/groups/group-004701-116c874f99d4_research.md`

## `sources/bpftrace/tests/runtime-tests.sh`
Purpose: root-only entrypoint for runtime integration tests. Important configuration: resolves `BPFTRACE_RUNTIME_TEST_EXECUTABLE` from `BPFTRACE_EXECUTABLE` or `../src/bpftrace`, prints `bpftrace --info`, then runs `python3 -u runtime/engine/main.py "$@"`. Dependencies/integration: shell wrapper around the Python runtime engine. Risks/study notes: assumes root and that the built binary lives in the expected relative location.
