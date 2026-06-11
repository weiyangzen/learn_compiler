# Research: sources/bcc/tools/criticalstat.py

Source group: `group-000079-ccdddd6e3371`
Grouped report: `Docs/researches/groups/group-000079-ccdddd6e3371_research.md`

## `sources/bcc/tools/criticalstat.py`
Purpose: detect long critical sections with IRQs or preemption disabled, excluding sections overlapping CPU idle.
Important symbols/config: per-CPU arrays `sts` and `isidle` track active section state and idle overlap; tracepoint template expands to `preemptirq:preempt_*` or `preemptirq:irq_*`; events carry timing, CPU, stack ID, and four caller/parent offsets.
Dependencies/integration: requires debugfs tracing events from specific kernel configs and uses `power:cpu_idle` plus `preemptirq:*`; user space resolves offsets relative to `_stext` and prints kernel stack traces.
Risks/study notes: correctness depends on tracepoint availability/config and on the overlap-state machine being complete; uses per-CPU single-slot state, so nested/overlapping same-CPU sections are not modeled; broad exception in `print_event` exits the tool on unexpected decode issues.
