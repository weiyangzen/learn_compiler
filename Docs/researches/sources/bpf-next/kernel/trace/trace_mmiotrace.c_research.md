# Research: sources/bpf-next/kernel/trace/trace_mmiotrace.c

Source group: `group-003951-4572d2aff0f3`
Grouped report: `Docs/researches/groups/group-003951-4572d2aff0f3_research.md`

## `sources/bpf-next/kernel/trace/trace_mmiotrace.c`
Purpose: implements the `mmiotrace` tracer, recording MMIO read/write/map events and emitting a custom textual stream including PCI device headers.

Important symbols/configuration: `mmio_trace_array`, overrun bookkeeping (`overrun_detected`, `prev_overruns`, `dropped_count`), lifecycle hooks `mmio_trace_init/reset/start`, pipe hooks `mmio_pipe_open()` / `mmio_close()` / `mmio_read()`, print helpers for RW/MAP/MARK records, and exported writers `mmio_trace_rw()`, `mmio_trace_mapping()`, `mmio_trace_printk()`.

Dependencies: `linux/mmiotrace.h`, PCI enumeration helpers, trace buffer/ring buffer APIs, `trace_output.h`, and tracer registration.

Integration role: registers tracer `mmiotrace`, enables/disables underlying MMIO instrumentation, prints PCI topology first through `pipe_open` state, then streams trace entries from the tracing buffer.

Risks: `mmio_trace_rw()` and `mmio_trace_mapping()` assume `mmio_trace_array` is valid when called. Event loss is tracked partly through local `dropped_count` and partly through ring-buffer overruns, so “lost events” reporting is best-effort and delayed. The comment notes `mmio_close()` is not called on pipe close.

Study notes: header iteration is stateful via `struct header_iter`; output format is domain-specific (`R/W/MAP/UNMAP/MARK` lines), not generic trace formatting.
