# Research: sources/bpf-next/drivers/infiniband/hw/irdma/trace_cm.h

Source group: `group-001993-8f6667264717`
Grouped report: `Docs/researches/groups/group-001993-8f6667264717_research.md`

## `sources/bpf-next/drivers/infiniband/hw/irdma/trace_cm.h`
- Purpose: declares the iRDMA CM tracepoint schema using Linux `TRACE_EVENT`/`DEFINE_EVENT`.
- Important symbols/configuration:
  - Helper declarations: `print_ip_addr`, `parse_iw_event_type`, `parse_cm_event_type`, `parse_cm_state`.
  - Trace system name: `TRACE_SYSTEM irdma_cm`.
  - Event families cover listener lifecycle, TOS/DCB, qhash programming, CM event delivery, CM node state transitions, open errors, and AH lifecycle.
  - Uses dynamic arrays for IP addresses and MACs in trace entries.
- Dependencies:
  - Includes `<linux/tracepoint.h>`, `<linux/trace_seq.h>`, and `main.h` for CM/device structs and enums.
  - Consumed by the trace infrastructure via `#include <trace/define_trace.h>`.
- Integration role:
  - Encodes the driver’s CM observability surface; the rest of the CM code can emit these typed events without hand-formatting.
- Risks:
  - Dynamic address arrays are always `4` `u32`s, so IPv4 uses the same storage shape as IPv6-like arrays in driver structs; readers need to respect `ipv4`.
  - The prototype parameter name `ivp4` in `print_ip_addr` declaration is a typo, but only cosmetic.
  - Trace payload copies raw pointers (`iwdev`, `cm_node`, `caller`), so trace consumers must treat them as debug-only.
- Study notes:
  - The `DECLARE_EVENT_CLASS` patterns show the major CM object models: listener-centric and node-centric.
  - The `TRACE_INCLUDE_*` footer is required for trace code generation; it is part of the ABI/tooling contract for kernel tracing.
