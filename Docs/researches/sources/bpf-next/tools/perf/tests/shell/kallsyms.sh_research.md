# Research: sources/bpf-next/tools/perf/tests/shell/kallsyms.sh

Source group: `group-004539-607b8e830a2a`
Grouped report: `Docs/researches/groups/group-004539-607b8e830a2a_research.md`

## `sources/bpf-next/tools/perf/tests/shell/kallsyms.sh`
- Purpose: smoke test for `perf kallsyms`.
- Important symbols/config: checks `/proc/kallsyms` readability, queries `schedule`, treats certain failures as permission-based skips, and confirms a bogus name (`ErlingHaaland`) reports not found.
- Dependencies/integration: relies on kernel symbol exposure and perf’s kallsyms parser.
- Risks/study notes: `kptr_restrict` and permission settings can turn this from functional test into skip.
