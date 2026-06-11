# Research: sources/bpf-next/net/ethtool/mm.c

Source group: `group-004059-949fef87abe9`
Grouped report: `Docs/researches/groups/group-004059-949fef87abe9_research.md`

## `sources/bpf-next/net/ethtool/mm.c`
- Purpose: generic-netlink support and core helper logic for MAC Merge / Frame Preemption state (`ETHTOOL_MSG_MM_*`), including software verification state machine helpers for drivers lacking hardware verification.
- Important symbols: request path uses `mm_prepare_data()`, `mm_fill_reply()`, `ethnl_set_mm()`, and `ethnl_mm_request_ops`. The reusable software-verification API is the second half: `ethtool_mmsv_init()`, `ethtool_mmsv_set_mm()`, `ethtool_mmsv_get_mm()`, `ethtool_mmsv_link_state_handle()`, `ethtool_mmsv_event_handle()`, `ethtool_mmsv_verify_timer()`, and `ethtool_dev_mm_supported()`.
- Dependencies: `ethtool_ops->{get_mm,set_mm,get_mm_stats}`, netlink helpers, timers, spinlocks, and driver-supplied `ethtool_mmsv_ops` callbacks (`configure_tx`, `configure_pmac`, `send_mpacket`).
- Integration role: both control plane and reusable implementation. The request side exposes MM state/config to userspace; the exported `mmsv_*` helpers let drivers reuse a core verification FSM rather than implement clause-99 style retries and event handling themselves.
- Risks: timer/event concurrency is central; state changes happen under `mmsv->lock`, with `timer_shutdown_sync()` used before reconfiguration. Validation in `ethnl_set_mm()` enforces key invariants (`verify_enabled` requires TX enabled; TX enabled requires pMAC enabled), but driver misuse of the helper callbacks could still desynchronize software and hardware state.
- Study notes: split study into two layers. First, the ethnl request ops are straightforward. Second, the `mmsv` state machine is the interesting reusable subsystem and worth tracing separately.
