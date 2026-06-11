# Research: sources/bpf-next/drivers/misc/sgi-xp/xpc.h

Source group: `group-002310-8fc78738bdc5`
Grouped report: `Docs/researches/groups/group-002310-8fc78738bdc5_research.md`

## `sources/bpf-next/drivers/misc/sgi-xp/xpc.h`
- Purpose: internal XPC architecture and protocol header describing reserved-page format, UV message formats, per-channel/per-partition state machines, control flags, and XPC arch-ops interface.
- Important symbols/config: version helpers `XPC_VERSION_*`, heartbeat timing defaults, reserved page `struct xpc_rsvd_page`, GRU MQ structs `xpc_gru_mq_uv`, activate/notify message headers, `struct xpc_channel`, `struct xpc_partition`, flag sets `XPC_C_*`, channel-control flags `XPC_CHCTL_*`, act-state enums `XPC_P_AS_*`, setup-state enums `XPC_P_SS_*`, `struct xpc_arch_operations`.
- Dependencies: builds on `xp.h`; references many cross-file globals/functions from XPC core and UV-specific implementation.
- Integration role: canonical map of XPC protocol/state machine and the architecture plug-in boundary.
- Risks: many state flags are tightly coupled to handshake sequencing; reserved-page layout is effectively inter-partition ABI; several fields are dual-use/overloaded between GRU transport and XPC internal queues.
- Study notes: if studying behavior, start with `struct xpc_channel.flags` and `struct xpc_arch_operations`; most runtime logic in `xpc_channel.c` and `xpc_main.c` is just state-machine driving over those definitions.
