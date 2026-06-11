# Research: sources/bpf-next/include/linux/can/dev.h

Source group: `group-003747-57281c885a10`
Grouped report: `Docs/researches/groups/group-003747-57281c885a10_research.md`

## `sources/bpf-next/include/linux/can/dev.h`
Purpose: main CAN netdevice-driver contract. Important symbols are `struct can_priv`, allocation/registration helpers, restart/bus-off control, timestamping hooks, ctrlmode helpers, and `can_dev_dropped_skb()` for transmit-path validation. Dependencies are broad CAN stack headers, netdevice, ethtool, gpio, workqueues, and skbuffs; integration role is the common private state and utility layer that most CAN drivers build on. Risk/study notes: ctrlmode combinations drive behavior in non-obvious ways (FD, XL-only, listen-only/restricted), and the dropped-skb helper performs policy plus stats updates, not just validation.
