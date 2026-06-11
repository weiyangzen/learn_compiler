# Research: sources/bpf-next/include/linux/rpmsg.h

Source group: `group-003808-17c3880adc80`
Grouped report: `Docs/researches/groups/group-003808-17c3880adc80_research.md`

## `sources/bpf-next/include/linux/rpmsg.h`
Purpose: core rpmsg bus API defining devices, endpoints, drivers, endian conversion helpers, and send/register primitives. Important symbols: `struct rpmsg_channel_info`, `struct rpmsg_device`, `struct rpmsg_endpoint`, `struct rpmsg_driver`, callbacks `rpmsg_rx_cb_t`/`rpmsg_flowcontrol_cb_t`, and APIs like `rpmsg_create_ept`, `rpmsg_send`, `rpmsg_register_device`.
Dependencies/integration: sits above rpmsg transports and below drivers; uses `device` model, krefs, mutexes, poll, and `uapi/linux/rpmsg.h`. Risks/study notes: endpoint lifetime and callback swapping are synchronization-sensitive; config-off stubs warn aggressively and return `-ENXIO`, so callers must tolerate absent rpmsg support.
