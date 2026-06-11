# Research: sources/bcc/tools/wakeuptime.py

Source group: `group-000083-feb68c6be9ae`
Grouped report: `Docs/researches/groups/group-000083-feb68c6be9ae_research.md`

## `sources/bcc/tools/wakeuptime.py`
Purpose: summarize blocked time from sleep to wakeup, keyed by the waker’s kernel stack plus waker/target comm names. Important symbols/configuration: `counts`, `start`, `stack_traces`, helpers `offcpu_sched_switch` and `wakeup`, `MINBLOCK_US`/`MAXBLOCK_US`, optional `FILTER` for `--pid` or `--useronly`, and raw-tracepoint vs kprobe variants. Dependencies/integration: BCC stack-trace map support, raw tracepoint support detection, batch delete capability detection for hash maps, and user-space folded or expanded stack printing using `printb`/`ksym`. Risks/study notes: timing is keyed by sleeping thread TID and deleted on wakeup, so missed starts or stack-storage exhaustion matter; the script explicitly warns on `-ENOMEM` stack IDs and exposes `--stack-storage-size` to mitigate lost stack traces.
