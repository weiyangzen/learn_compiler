# Research: sources/bpf-next/drivers/media/cec/core/cec-api.c

Source group: `group-002099-52ceee007d3e`
Grouped report: `Docs/researches/groups/group-002099-52ceee007d3e_research.md`

## `sources/bpf-next/drivers/media/cec/core/cec-api.c`
- Purpose: character-device userspace API layer implementing poll/ioctl/open/release and per-filehandle queues/modes.
- Important symbols: `cec_poll`, `cec_ioctl`, `cec_open`, `cec_release`, mode helpers `cec_g_mode`/`cec_s_mode`, and ioctl backends for caps/physical address/logical addresses/connector info/transmit/receive/event dequeue.
- Dependencies/integration: sits on top of adapter internals from `cec-priv.h`, exposes `cec_devnode_fops` used by `cec-core.c`, and coordinates exclusive initiator/follower semantics with the core adapter state.
- Risks: user-copy boundaries, blocking waits, and lifetime rules around pending transmits are critical; `cec_release` intentionally detaches pending xfers instead of canceling all driver-side work synchronously.
- Study notes: busy-policy is centralized in `cec_is_busy`; monitor modes require capabilities and privilege checks; initial state/HPD/5V events are queued during open.
