# Research: sources/bpf-next/net/bluetooth/mgmt_util.c

Source group: `group-004036-4877eefddf33`
Grouped report: `Docs/researches/groups/group-004036-4877eefddf33_research.md`

## `sources/bpf-next/net/bluetooth/mgmt_util.c`
Purpose: shared management-plane utilities for building/sending mgmt events and tracking pending mgmt and mesh operations.

Important symbols/configuration:
- `create_monitor_ctrl_event()` creates monitor-channel copies of mgmt status/complete events with timestamps and cookies.
- `mgmt_alloc_skb()`, `mgmt_send_event_skb()`, `mgmt_send_event()` build/send mgmt packets with `struct mgmt_hdr`.
- `mgmt_cmd_status()` and `mgmt_cmd_complete()` queue direct replies to a requesting socket and mirror them to the monitor channel.
- Pending-command helpers: `mgmt_pending_new/add/find/foreach/remove/free/listed/valid`.
- Mesh helpers: `mgmt_mesh_foreach/next/find/add/remove`.

Dependencies/integration:
- Depends on HCI monitor transport (`hci_send_monitor_ctrl_event`, `HCI_CHANNEL_MONITOR`) and socket/channel helpers.
- Uses `hdev->mgmt_pending`, `hdev->mgmt_pending_lock`, and `hdev->mesh_pending` as integration points into `struct hci_dev`.

Risks:
- `mgmt_pending_foreach()` invokes callbacks while holding `mgmt_pending_lock`; callbacks must not recurse into code that needs the same lock.
- `mgmt_mesh_add()` copies `len` bytes into fixed `param[]`; safety depends on callers respecting `sizeof(struct mgmt_cp_mesh_send) + 31`.
- `mgmt_pending_valid()` removes from the list but does not free; caller must finish lifecycle correctly.

Study notes:
- Event sending has two audiences: requester socket and monitor socket; timestamp reuse keeps them correlated.
- The pending-command helpers are lightweight list primitives, not a full state machine.
