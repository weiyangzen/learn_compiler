# Research: sources/bpf-next/include/net/bluetooth/hci_core.h

Source group: `group-003830-2514c8d86458`
Grouped report: `Docs/researches/groups/group-003830-2514c8d86458_research.md`

## `sources/bpf-next/include/net/bluetooth/hci_core.h`
- Purpose: internal runtime model for the Bluetooth HCI core: devices, connections, discovery cache, keys/IRKs/LTKs, advertising instances/monitors, callbacks, and management-facing APIs.
- Important symbols: `struct hci_dev` and `struct hci_conn` are the dominant state carriers; `struct discovery_state`, `struct hci_conn_hash`, `struct adv_info`, `struct adv_monitor`, key/IRK/LTK structs, `struct hci_cb`, plus many inline lookup/count/capability helpers and management/event prototypes.
- Dependencies/integration: builds directly on `bluetooth.h`, `hci.h`, `hci_drv.h`, `hci_sync.h`, `hci_sock.h`, and `coredump.h`. It bridges controller runtime, workqueues, sysfs/debugfs, management channels, SMP material, and upper protocols like L2CAP/SCO/ISO.
- Integration role: this is the main in-kernel Bluetooth orchestration contract. Driver callbacks live in `struct hci_dev`; upper protocols are notified through callback tables and exported helpers; mgmt and monitor paths are also declared here.
- Risks/study notes: concurrency is the main complexity: mutexes, SRCU/RCU, delayed work, device refs, and custom refcount/hold semantics for `hci_conn`. The large number of feature/quirk-derived helper macros means behavior is highly config- and controller-capability-dependent.
