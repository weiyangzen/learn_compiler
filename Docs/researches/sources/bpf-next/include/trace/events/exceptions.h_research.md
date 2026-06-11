# Research: sources/bpf-next/include/trace/events/exceptions.h

Source group: `group-003855-3f4a2966cc90`
Grouped report: `Docs/researches/groups/group-003855-3f4a2966cc90_research.md`

## `sources/bpf-next/include/trace/events/exceptions.h`
- Purpose: tracepoints for user and kernel page faults.
- Important symbols/configuration: event class `exceptions` records fault address, instruction pointer from `instruction_pointer(regs)`, and raw error code; instantiated as `page_fault_user` and `page_fault_kernel`.
- Dependencies: `linux/tracepoint.h`.
- Integration role: provides a minimal exception trace ABI focused on page-fault classification by context plus fault/IP correlation.
- Risks: `TP_printk` uses `%ps` for both address and IP, so symbolized output is best-effort and may be less useful for non-symbol addresses. The include guard name still references page faults (`_TRACE_PAGE_FAULT_H`) rather than `exceptions`.
- Study notes: very small header; the main semantic distinction is the event name, not differing payload shape.
