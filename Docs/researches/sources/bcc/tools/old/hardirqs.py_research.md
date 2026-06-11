# Research: sources/bcc/tools/old/hardirqs.py

Source group: `group-000081-4ea710fbd56b`
Grouped report: `Docs/researches/groups/group-000081-4ea710fbd56b_research.md`

## `sources/bcc/tools/old/hardirqs.py`
Purpose: summarizes hard IRQ counts or execution time, either as totals or histograms. Important symbols: `irq_key_t`, maps `start`, `irqdesc`, histogram `dist`, `count_only()`, `trace_start()`, `trace_completion()`, and `STORE` code generation based on CLI mode. Dependencies/integration: hooks `handle_irq_event_percpu`, reads `irq_desc->action->name`, and uses histogram helpers from BCC. Risks/study notes: kprobe choice is explicitly acknowledged as inferior to tracepoints; timing mode keys start state by current PID, which is acceptable in hardirq context but non-obvious; count mode forbids nanoseconds/dist because semantics would conflict.
