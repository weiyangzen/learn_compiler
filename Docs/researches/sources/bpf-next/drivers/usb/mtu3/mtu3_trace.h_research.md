# Research: sources/bpf-next/drivers/usb/mtu3/mtu3_trace.h

Source group: `group-003446-e22933f2028e`
Grouped report: `Docs/researches/groups/group-003446-e22933f2028e_research.md`

## `sources/bpf-next/drivers/usb/mtu3/mtu3_trace.h`
- Purpose: Tracepoint definitions for MTU3 logs, interrupts, requests, GPDs, and endpoint state.
- Important symbols:
  - Events: `mtu3_log`, `mtu3_u3_ltssm_isr`, `mtu3_u2_common_isr`, `mtu3_qmu_isr`.
  - Event classes reused across call sites: `mtu3_log_setup`, `mtu3_log_request`, `mtu3_log_gpd`, `mtu3_log_ep`.
- Dependencies/integration:
  - Depends on MTU3 types from `mtu3.h` and Linux tracepoint machinery.
  - Included by runtime code and compiled via `define_trace.h`.
- Risks:
  - Trace payloads dereference live pointers like `mreq->gpd` and `gpd->dw*`; call sites must ensure valid objects.
- Study notes:
  - Good map of driver observability: request lifecycle, GPD lifecycle, endpoint enable/disable/halt, and QMU interrupt summaries.
