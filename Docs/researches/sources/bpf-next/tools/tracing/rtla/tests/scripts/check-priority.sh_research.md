# Research: sources/bpf-next/tools/tracing/rtla/tests/scripts/check-priority.sh

Source group: `group-004679-6eb209e02bd8`
Grouped report: `Docs/researches/groups/group-004679-6eb209e02bd8_research.md`

## `sources/bpf-next/tools/tracing/rtla/tests/scripts/check-priority.sh`
- Purpose: helper script that asserts processes matching a name prefix have the expected scheduler policy/priority output from `chrt -p`.
- Important symbols/config: `pgrep ^$1` locates PIDs, then each PID is checked by parsing the first and last colon-separated lines of `chrt -p`; success prints `Priorities are set correctly`.
- Dependencies/integration: depends on `pgrep`, `chrt`, `cut`, `head`, `tail`, `grep`; likely used from higher-level rtla tests verifying priority propagation.
- Risks/study notes: process-name matching is regex-based and unquoted; repeated `chrt -p` invocation per PID is inefficient but acceptable for test usage.
