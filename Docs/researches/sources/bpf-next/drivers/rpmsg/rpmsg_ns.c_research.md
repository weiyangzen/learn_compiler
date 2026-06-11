# Research: sources/bpf-next/drivers/rpmsg/rpmsg_ns.c

Source group: `group-003141-1ec4dada7e24`
Grouped report: `Docs/researches/groups/group-003141-1ec4dada7e24_research.md`

## `sources/bpf-next/drivers/rpmsg/rpmsg_ns.c`
- Purpose: RPMsg name-service pseudo-driver for dynamic channel discovery/destruction announcements.
- Important symbols: `rpmsg_ns_register_device()` forces NS addresses and driver override `"rpmsg_ns"`. `rpmsg_ns_cb()` consumes `struct rpmsg_ns_msg` and maps it into `rpmsg_create_channel()` or `rpmsg_release_channel()`.
- Core logic: validates fixed message size, forcibly null-terminates the remote name, logs create/destroy, sets `dst` from the remote-announced address, and materializes or removes a channel on the parent transport device.
- Dependencies/integration: used by transports that support name service, notably virtio RPMsg when `VIRTIO_RPMSG_F_NS` is negotiated.
- Risks: only basic validation is done; remote names/addresses are trusted beyond size and termination. Local source address stays `RPMSG_ADDR_ANY`, so backend address assignment remains transport-specific.
- Study notes: this file turns wire-level service advertisements into actual `rpmsg_device` lifecycle events.
