# Research: sources/bpf-next/drivers/platform/surface/aggregator/ssh_request_layer.c

Source group: `group-003077-83c503cf1918`
Grouped report: `Docs/researches/groups/group-003077-83c503cf1918_research.md`

## `sources/bpf-next/drivers/platform/surface/aggregator/ssh_request_layer.c`
Builds a request/response layer on top of the packet layer: request queueing, bounded pending window (`SSH_RTL_MAX_PENDING=3`), workqueue-driven transmit batching, response matching by request ID, request timeouts, flush semantics, and cancellation. Key symbols are `ssh_rtl_submit()`, `ssh_rtl_cancel()`, `ssh_rtl_flush()`, `ssh_rtl_shutdown()`, packet callback `ssh_rtl_packet_callback()`, and RX command dispatch through `sshp_parse_command()`. Integration is tight with `ssh_ptl`; main risks are race-heavy cancellation logic and a visible initialization gap in `ssh_rtl_init()` where `rtl->state` is not explicitly zeroed before use.
