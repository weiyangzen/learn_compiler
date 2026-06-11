# Research: sources/bpf-next/tools/testing/selftests/sparc64/run.sh

Source group: `group-004667-dc6403455824`
Grouped report: `Docs/researches/groups/group-004667-dc6403455824_research.md`

## `sources/bpf-next/tools/testing/selftests/sparc64/run.sh`
Purpose: top-level sparc64 runner that delegates into the `drivers` subdirectory. Dependencies/integration: invoked as the installed `TEST_PROGS` entrypoint. Risks/study notes: intentionally trivial; any test selection logic lives below.
