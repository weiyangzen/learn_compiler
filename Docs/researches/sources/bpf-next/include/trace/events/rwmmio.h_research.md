# Research: sources/bpf-next/include/trace/events/rwmmio.h

Source group: `group-003858-9da4b32a80a5`
Grouped report: `Docs/researches/groups/group-003858-9da4b32a80a5_research.md`

## `sources/bpf-next/include/trace/events/rwmmio.h`
Purpose: traces MMIO reads/writes before and after the access. Important symbols/configuration: shared `rwmmio_rw_template` backs `rwmmio_write` and `rwmmio_post_write`, while `rwmmio_read` and `rwmmio_post_read` are separate; payloads include caller and caller0 PCs, access width, value when applicable, and the MMIO address, with `%pS` symbol resolution for both call sites. Dependencies: `linux/tracepoint.h` and `__iomem` pointer types. Integration role: generic instrumentation surface for low-level device register access tracing. Risks/study notes: raw MMIO addresses and values are exposed, and the distinction between pre/post phases is encoded by event name rather than an explicit field.
