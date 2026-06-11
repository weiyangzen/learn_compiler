# Research: sources/bpf-next/drivers/usb/gadget/udc/aspeed-vhub/ep0.c

Source group: `group-003421-772ad4e913cd`
Grouped report: `Docs/researches/groups/group-003421-772ad4e913cd_research.md`

## `sources/bpf-next/drivers/usb/gadget/udc/aspeed-vhub/ep0.c`
- Purpose: EP0 state machine for both the root vHub control endpoint and each per-port gadget control endpoint.
- Important symbols/config: `ast_vhub_reply()` and `__ast_vhub_simple_reply()` emit control responses; `ast_vhub_ep0_handle_setup()` parses SETUP packets, handles standard hub/device requests, or delegates to the gadget driver; `ast_vhub_ep0_handle_ack()` advances token/data/status/stall states; `ast_vhub_ep0_queue()/dequeue()` implement the `usb_ep_ops` interface for EP0.
- Dependencies/integration: uses `ast_vhub_std_hub_request()`, `ast_vhub_class_hub_request()`, and `ast_vhub_std_dev_request()` for built-in request handling; queues gadget-driver responses by calling the EP0 `queue` op directly after setup processing.
- Risks: EP0 is a strict single-request state machine, so any stale queued request or state mismatch leads to warnings/stalls; several paths deliberately stall to recover hardware state; internal vs gadget-visible requests share the same queue object.
- Study notes: follow `ep0_state_token/data/status/stall` transitions and how IN vs OUT direction changes both the control register programming and the completion path.
