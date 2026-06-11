# Research: sources/bpf-next/include/net/bluetooth/bluetooth.h

Source group: `group-003830-2514c8d86458`
Grouped report: `Docs/researches/groups/group-003830-2514c8d86458_research.md`

## `sources/bpf-next/include/net/bluetooth/bluetooth.h`
- Purpose: top-level internal Bluetooth stack header defining protocol numbers, socket options, Bluetooth socket state, SKB control blocks, helper alloc/send paths, and common logging/utilities.
- Important symbols: protocol IDs (`BTPROTO_*`), socket opts (`BT_SECURITY`, `BT_POWER`, `BT_PHY`, `BT_ISO_QOS`, `BT_CODEC`), `bdaddr_t` and address helpers, `struct bt_sock`, `struct bt_sock_list`, `struct bt_skb_cb`, `bt_skb_sendmsg()` / `bt_skb_sendmmsg()`, and state enum `bt_sock_state`.
- Dependencies/integration: sits above generic sockets/sk_buffs and below HCI/L2CAP/SCO/ISO implementations. Includes procfs/debugfs/sysfs-facing declarations and feature-guarded init/exit hooks.
- Integration role: central shared contract across BlueZ kernel subsystems; later headers (`hci.h`, `hci_core.h`, `l2cap.h`, `iso.h`) build on its address, socket, and skb conventions.
- Risks/study notes: the `skb->cb` overlay is dense and shared across multiple protocol roles, so layout assumptions matter. Many APIs depend on config options (`CONFIG_BT_FEATURE_DEBUG`, `CONFIG_BT_BREDR`, `CONFIG_BT_LE`) and socket shutdown/error sequencing.
