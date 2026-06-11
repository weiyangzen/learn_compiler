# Research: sources/bpf-next/drivers/s390/cio/trace.h

Source group: `group-003157-0c319a85ad7c`
Grouped report: `Docs/researches/groups/group-003157-0c319a85ad7c_research.md`

## `sources/bpf-next/drivers/s390/cio/trace.h`
- Purpose: tracepoint schema for low-level CIO operations, interrupts, and CHSC traffic.
- Important symbols: event classes `s390_class_schib`, `s390_class_schid`, events such as `s390_cio_stsch`, `s390_cio_tsch`, `s390_cio_ssch`, `s390_cio_chsc`, `s390_cio_interrupt`, `s390_cio_stcrw`.
- Dependencies: tracepoint framework, CIO/ORB/CHSC structs, lowcore access for `tpi`.
- Integration role: observability contract used by `ioasm.c` wrappers and interrupt paths.
- Risks: the `s390_cio_chsc` `TP_fast_assign` block uses `entry->request/response` instead of `__entry->...` in the visible snippet, which looks like a compile-time typo. CHSC payload capture is truncated to fixed 64-byte request/response windows.
- Study notes: good reference for which fields the subsystem considers diagnostically important.
