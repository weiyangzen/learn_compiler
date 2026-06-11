# Research: sources/bpf-next/drivers/platform/surface/aggregator/ssh_request_layer.h

Source group: `group-003077-83c503cf1918`
Grouped report: `Docs/researches/groups/group-003077-83c503cf1918_research.md`

## `sources/bpf-next/drivers/platform/surface/aggregator/ssh_request_layer.h`
Defines `struct ssh_rtl`, the request-layer state container around an embedded `ssh_ptl`, plus queue/pending lists, TX work item, timeout reaper, and event callback ops. Public API covers request-layer submit/cancel/init/start/flush/shutdown/destroy plus `ssh_request_init()`, while `ssh_request_rtl()` recovers the parent RTL from `rqst->packet.ptl`. The header’s main study value is how request state is layered over packet state without duplicating transport ownership.
