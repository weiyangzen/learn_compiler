# Research: sources/bpf-next/drivers/net/can/dev/dev.c

Source group: `group-002355-1b17ace6d631`
Grouped report: `Docs/researches/groups/group-002355-1b17ace6d631_research.md`

## `sources/bpf-next/drivers/net/can/dev/dev.c`
Core SocketCAN device infrastructure: state transitions, restart/bus-off handling, candev allocation/free, capability/MTU setup, registration checks, generic timestamp ops, transceiver termination support, and shared open/close helpers. Important entry points are `alloc_candev_mqs()`, `register_candev()`, `open_candev()`, `close_candev()`, `can_bus_off()`, `can_change_state()`, and the capability helpers for FD/XL. It integrates every hardware driver with netdev, netlink, restart workqueues, GPIO-described termination, and CAN mid-layer semantics. Study note: this file encodes many policy constraints drivers rely on indirectly, especially restart behavior and registration-time consistency checks.
