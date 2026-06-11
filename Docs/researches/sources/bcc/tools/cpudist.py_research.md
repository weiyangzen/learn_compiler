# Research: sources/bcc/tools/cpudist.py

Source group: `group-000079-ccdddd6e3371`
Grouped report: `Docs/researches/groups/group-000079-ccdddd6e3371_research.md`

## `sources/bcc/tools/cpudist.py`
Purpose: histogram of on-CPU or off-CPU time, optionally per PID/TID, with optional namespace-aware PID translation and aggregate extension stats.
Important symbols/config: `start` map keyed by `{pid,cpu}`; `dist` is either global or keyed by `{id,slot}`; optional `extension` array accumulates total/count; idle exclusion defaults to `pid==0` unless `-I`.
Dependencies/integration: attaches to `finish_task_switch` kprobe regex; uses `bpf_get_ns_current_pid_tgid` when supported and stores translation in `ns_pid`; max map size uses `/proc/sys/kernel/pid_max`.
Risks/study notes: scheduler timing is inferred from switch boundaries and can drop backward-time anomalies; namespace translation path depends on kernel >= 5.7; mixed PID/TID/per-process modes change histogram section semantics.
