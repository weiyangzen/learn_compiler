# Research: sources/bpf-next/tools/perf/tests/shell/common/init.sh

Source group: `group-004539-607b8e830a2a`
Grouped report: `Docs/researches/groups/group-004539-607b8e830a2a_research.md`

## `sources/bpf-next/tools/perf/tests/shell/common/init.sh`
- Purpose: shared shell-test runtime library.
- Important symbols/config: sources `settings.sh` and `patterns.sh`, defines result printers, runmode-based skipping, environment detection (`detect_baremetal`, `detect_intel`, `detect_amd`), probe availability checks, `clear_all_probes()`, and `check_sdt_support()`.
- Dependencies/integration: foundational for most shell tests in this subset.
- Risks/study notes: writes directly to tracing control files, so tests using it assume adequate privilege and tracefs/debugfs layout.
