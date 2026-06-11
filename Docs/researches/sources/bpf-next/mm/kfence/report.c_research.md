# Research: sources/bpf-next/mm/kfence/report.c

Source group: `group-004002-acc9844e4789`
Grouped report: `Docs/researches/groups/group-004002-acc9844e4789_research.md`

## `sources/bpf-next/mm/kfence/report.c`
- Purpose: KFENCE error formatting, fault-policy selection, object/stack dumping, and optional object-info export for printk/slab diagnostics.
- Important symbols/config: boot param `kfence.fault=report/oops/panic`, `seq_con_printf()`, `get_stack_skipnr()`, `kfence_print_stack()`, `kfence_print_object()`, `kfence_report_error()`, `kfence_handle_fault()`, optional `__kfence_obj_info()`.
- Dependencies: stack trace capture, seq_file/printk dual output, lockdep, panic/warn/taint handling, `trace_error_report_end`, arch function prefix filtering.
- Integration role: all KFENCE-detected bugs funnel through `kfence_report_error()`, which prints header, access details, object history, and stack trace, then returns the configured action consumed by `kfence_handle_fault()`.
- Risks: stack frame filtering is heuristic and symbol-name based; compiler tail calls/arch prefixes are handled but still fragile. Reporting may happen in printk-unfriendly contexts, so the code disables lockdep and accepts some risk to get diagnostics out.
- Study notes: compare this flow with KASAN’s `report.c`: both taint and honor panic-on-warn style behavior, but KFENCE reports object lifecycle from its own metadata rather than shadow/tags.
