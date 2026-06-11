# Research: sources/bpf-next/drivers/rpmsg/rpmsg_char.c

Source group: `group-003141-1ec4dada7e24`
Grouped report: `Docs/researches/groups/group-003141-1ec4dada7e24_research.md`

## `sources/bpf-next/drivers/rpmsg/rpmsg_char.c`
- Purpose: `/dev/rpmsg*` endpoint character devices for userspace message exchange.
- Important symbols: `rpmsg_eptdev` holds the cdev/device, backing `rpmsg_device`, endpoint pointer, SKB receive queue, waitqueue, optional `default_ept` reuse, and flow-control flags. `rpmsg_ept_cb()` queues inbound messages; `rpmsg_ept_flow_cb()` reports remote flow-control changes.
- Core logic: open either reuses the channel’s default endpoint or creates a fresh endpoint, then attaches callbacks. `read_iter()` blocks on queued SKBs, `write_iter()` copies user data into a kernel buffer and sends with `rpmsg_sendto()`/`rpmsg_trysendto()`, `poll()` combines receive readiness, flow updates, and backend TX readiness, and `ioctl()` exposes flow-control plus endpoint destruction.
- Dependencies/integration: built on RPMsg core APIs and `rpmsg_internal.h`; probe binds to rpmsg services `"rpmsg-raw"` and `"rpmsg_chrdev"`. Child endpoint devices can also be created by the control device path.
- Risks: reads are message-based but not preserving leftovers; if userspace reads fewer bytes than `skb->len`, the rest of that message is dropped. `RPMSG_SET_INCOMING_FLOWCONTROL` assumes a live endpoint. Removal nulls `rpdev` and wakes waiters, so user-visible errors transition from `-ENETRESET`/`-EPIPE`.
- Study notes: `default_ept` is the key distinction between “channel default endpoint exposed as a char device” and “dynamically created endpoint char device.”
