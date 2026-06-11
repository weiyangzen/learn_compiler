# Research: sources/bpf-next/drivers/misc/mei/mei-trace.h

Source group: `group-002307-5e9e799bdfa9`
Grouped report: `Docs/researches/groups/group-002307-5e9e799bdfa9_research.md`

## `sources/bpf-next/drivers/misc/mei/mei-trace.h`
Purpose: tracepoint definitions for MMIO and PCI config access.

Important symbols/configuration:
- `TRACE_EVENT(mei_reg_read)`, `TRACE_EVENT(mei_reg_write)`, `TRACE_EVENT(mei_pci_cfg_read)`.
- Each event records device name, register label, offset, value, and for PCI config reads the return code.

Dependencies:
- Used by `hw-me.c` and `hw-txe.c` register access wrappers.

Integration role:
- Standardized tracing surface for transport-level observability.

Risks:
- Low risk; output fidelity depends on callers passing meaningful register-name strings.

Study notes:
- The transport backends call these tracepoints in hot paths, so they are useful for reconstructing reset/IRQ/PG sequences during debugging.
