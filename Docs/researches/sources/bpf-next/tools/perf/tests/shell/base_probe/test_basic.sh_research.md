# Research: sources/bpf-next/tools/perf/tests/shell/base_probe/test_basic.sh

Source group: `group-004539-607b8e830a2a`
Grouped report: `Docs/researches/groups/group-004539-607b8e830a2a_research.md`

## `sources/bpf-next/tools/perf/tests/shell/base_probe/test_basic.sh`
- Purpose: simple `perf probe` CLI sanity checks.
- Important symbols/config: optionally validates `--help` manpage text, always validates bare `perf probe` usage output, and checks `--quiet` suppresses output for add/delete.
- Dependencies/integration: uses common init/helpers and requires kprobe support.
- Risks/study notes: help-text tests are brittle by nature and depend on build/manpage integration.
