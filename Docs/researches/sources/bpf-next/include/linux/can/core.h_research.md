# Research: sources/bpf-next/include/linux/can/core.h

Source group: `group-003747-57281c885a10`
Grouped report: `Docs/researches/groups/group-003747-57281c885a10_research.md`

## `sources/bpf-next/include/linux/can/core.h`
Purpose: public PF_CAN core interface for protocol modules. Important symbols are `struct can_proto`, `CAN_REQUIRED_SIZE`, and registration / RX filter / send / skb UID / socket destructor APIs. Dependencies are socket, skb, and netdevice types; integration role is the boundary between protocol modules (`raw`, `bcm`, `isotp`, etc.) and the AF_CAN core. Risk/study note: `can_rx_register()` couples device, filter, callback, opaque data, and optional socket ownership, so unregister symmetry matters.
