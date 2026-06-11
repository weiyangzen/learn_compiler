# Research: sources/bpf-next/drivers/scsi/fnic/fnic_trace.h

Source group: `group-003204-3c63d632f8b6`
Grouped report: `Docs/researches/groups/group-003204-3c63d632f8b6_research.md`

## `sources/bpf-next/drivers/scsi/fnic/fnic_trace.h`
Purpose: shared FNIC tracing ABI/header for in-memory trace record layouts, FC trace framing, and the primary `FNIC_TRACE()` instrumentation macro. Important symbols/config: fixed record sizes (`FNIC_ENTRY_SIZE_BYTES`, `FC_TRC_SIZE_BYTES`), frame-type tags (`FNIC_FC_RECV/SEND/LE`), packed trace structs (`fnic_trace_data`, `fc_trace_hdr`), address arithmetic macro `FC_TRACE_ADDRESS()`, and the `FNIC_TRACE()` macro that stamps jiffies, function address, host/tag, and five payload words. Dependencies/integration: exported globals couple this header to trace buffer setup in `fnic_trace.c`; debugfs helpers and trace init/teardown entry points are declared for the rest of the FNIC driver. Risks/study notes: several interfaces expose raw packed layouts and fixed-size assumptions, so any tooling consuming dumps is tightly coupled; the trace macro depends on callers passing pointer/integer-like values safely castable to `unsigned long`/`u64`.
