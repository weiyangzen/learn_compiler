# Research: sources/bpftrace/scripts/compare_tool_speed.sh

Source group: `group-004687-8d07c87bf02f`
Grouped report: `Docs/researches/groups/group-004687-8d07c87bf02f_research.md`

## `sources/bpftrace/scripts/compare_tool_speed.sh`
Purpose: compare compile/test speed of shipped tools between an “old” and “new” `bpftrace`. Important configuration: only `TESTMODE=codegen` is accepted, timing uses `/usr/bin/time -f%e`, threshold defaults to `1` second, and `bc` computes differences/marking. Dependencies/integration: performance smoke-test for `--test codegen`; formats aligned per-tool output by longest script name. Risks/study notes: exit-status check again only sees the second command; use of backticks and external `bc` is dated; assumes elapsed time stability and that “binary B is newer”.
