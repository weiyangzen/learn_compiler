# Research: sources/bcc/tools/funclatency.py

Source group: `group-000080-ef043ae8fb10`
Grouped report: `Docs/researches/groups/group-000080-ef043ae8fb10_research.md`

## `sources/bcc/tools/funclatency.py`
- Purpose: measures function execution latency from entry to return and prints histograms, optionally split per matched function and with limited support for nested/recursive calls.
- Important symbols/config: `need_key = args.function or (library and not args.pid)` decides whether histogram keys include `(ip,pid)`; `-l/--level` switches from single timestamp storage to a per-thread LIFO stack (`func_stack_t`) for nested recursion handling; `avg` array stores total latency and count.
- Dependencies/integration: attaches entry/return kprobes or uprobes by regex; uses `BPF.sym` for section labels; wildcard-to-regex rewrite is enabled unless `-r` is passed.
- Risks/study notes: without `--level > 1`, only innermost invocations are correlated correctly; keyed mode for user-space without `--pid` uses `tgid` in keys to disambiguate processes; generated C is complex and verifier-sensitive because multiple templates are conditionally spliced.
