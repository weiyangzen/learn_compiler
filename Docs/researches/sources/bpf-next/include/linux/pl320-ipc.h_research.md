# Research: sources/bpf-next/include/linux/pl320-ipc.h

Source group: `group-003799-402119aa2ed6`
Grouped report: `Docs/researches/groups/group-003799-402119aa2ed6_research.md`

## `sources/bpf-next/include/linux/pl320-ipc.h`
Minimal declaration header for a PL320 IPC facility. It exports `pl320_ipc_transmit()` and notifier registration/unregistration for inbound events. There is no structure or protocol definition here, so consumers must rely on external implementation for payload format and notifier calling context; that is the main risk.
