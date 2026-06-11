# Research: sources/bcc/tools/hardirqs.py

Source group: `group-000080-ef043ae8fb10`
Grouped report: `Docs/researches/groups/group-000080-ef043ae8fb10_research.md`

## `sources/bcc/tools/hardirqs.py`
- Purpose: summarizes hard IRQ handler counts or execution time, either as totals or log2 histograms, using IRQ tracepoints instead of legacy kprobes.
- Important symbols/config: `entry_key_t` includes both `tid` and `cpu_id` to handle idle-thread IRQs correctly; `irqnames` tracks handler names between entry/exit; `-C/-d/-N/-c` switch count mode, histogram mode, nanoseconds, and CPU filtering.
- Dependencies/integration: depends on `irq:irq_handler_entry` and `irq:irq_handler_exit` tracepoints and filters out `IRQ_NONE` returns; output uses either `dist.print_log2_hist()` or manual sorted totals.
- Risks/study notes: timing mode relies on matching entry/exit via `(current pid_tgid, cpu)` rather than IRQ number alone; in highly irregular handler flows, missed starts or lost names simply drop samples.
