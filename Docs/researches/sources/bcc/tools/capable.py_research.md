# Research: sources/bcc/tools/capable.py

Source group: `group-000079-ccdddd6e3371`
Grouped report: `Docs/researches/groups/group-000079-ccdddd6e3371_research.md`

## `sources/bcc/tools/capable.py`
Purpose: trace `cap_capable()` security capability checks, optionally audit-only, PID-filtered, container-filtered, stack-traced, and deduplicated.
Important symbols/config: event payload includes `tgid/pid/uid/cap/audit/insetid/comm` and optional stack IDs; `seen` hash suppresses duplicates under `--unique`; capability number to name mapping is maintained in Python.
Dependencies/integration: uses `filter_by_containers(args)` to inject cgroup/mount-namespace filters; optional `BPF_STACK_TRACE(stacks)` and `bpf_get_current_cgroup_id()` support dedupe by process or cgroup.
Risks/study notes: decoding of `cap_opt` depends on `CAP_OPT_NONE` availability; uniqueness can hide repeated events that differ only in runtime context; stack lookup failures are partially tolerated via `-EFAULT` check.
