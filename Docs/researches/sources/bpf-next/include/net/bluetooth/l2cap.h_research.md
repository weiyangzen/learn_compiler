# Research: sources/bpf-next/include/net/bluetooth/l2cap.h

Source group: `group-003830-2514c8d86458`
Grouped report: `Docs/researches/groups/group-003830-2514c8d86458_research.md`

## `sources/bpf-next/include/net/bluetooth/l2cap.h`
- Purpose: internal and ABI-heavy L2CAP header covering socket options, wire protocol structs, configuration constants, channel/connection runtime objects, and L2CAP operations hooks.
- Important symbols: default MTUs/timeouts; socket ABI structs `sockaddr_l2`, `l2cap_options`, `l2cap_conninfo`; wire headers/commands (`l2cap_hdr`, `l2cap_cmd_hdr`, conn/conf/info/ECRED structs); runtime `struct l2cap_chan`, `struct l2cap_conn`, `struct l2cap_ops`, `struct l2cap_pinfo`; numerous mode/flag/state enums and timer/sequence helpers.
- Dependencies/integration: layered on Bluetooth socket/HCI infrastructure; `struct l2cap_conn` wraps an `hci_conn`/`hci_chan`, and ops callbacks tie channel logic to upper protocol/socket handlers.
- Integration role: combines on-the-wire L2CAP protocol definition with in-kernel channel engine state for basic, ERTM, streaming, LE credit-based, and enhanced credit-based modes.
- Risks/study notes: this is one of the densest state-machine headers in the set. Reliability/flow-control fields, timers, retransmission queues, sequence math, and multiple mode-specific states suggest that behavioral understanding requires pairing this with the implementation. The public socket ABI and packed command structs are also size-sensitive.
