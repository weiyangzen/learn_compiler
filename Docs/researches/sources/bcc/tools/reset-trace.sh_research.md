# Research: sources/bcc/tools/reset-trace.sh

Source group: `group-000081-4ea710fbd56b`
Grouped report: `Docs/researches/groups/group-000081-4ea710fbd56b_research.md`

## `sources/bcc/tools/reset-trace.sh`
Purpose: administrative recovery script that resets debugfs tracing state after a crashed BCC session, with optional `-F` force for non-BCC tracing files too. Important symbols/config: `tracing=/sys/kernel/debug/tracing`, helpers `writefile()` and `checkfile()`, and target files like `kprobe_events`, `uprobe_events`, `current_tracer`, `events/enable`, `tracing_on`. Dependencies/integration: operates directly on tracing control files, not BCC APIs. Risks/study notes: intentionally conservative unless `-F` is used; `writefile()`/`checkfile()` compare non-comment contents, so multi-line/format drift matters; forcing can disrupt unrelated ftrace sessions.
