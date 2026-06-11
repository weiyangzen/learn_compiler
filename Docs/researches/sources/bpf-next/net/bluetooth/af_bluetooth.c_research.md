# Research: sources/bpf-next/net/bluetooth/af_bluetooth.c

Source group: `group-004030-bdfc26e042e1`
Grouped report: `Docs/researches/groups/group-004030-bdfc26e042e1_research.md`

## `sources/bpf-next/net/bluetooth/af_bluetooth.c`
- Purpose: Core AF_BLUETOOTH socket family implementation and shared socket helpers for protocol modules.
- Important symbols: `bt_sock_register/unregister`, `bt_sock_create`, `bt_sock_alloc`, accept-queue helpers, `bt_sock_recvmsg`, `bt_sock_stream_recvmsg`, `bt_sock_poll`, `bt_sock_ioctl`, procfs/debugfs/sysfs/module init paths.
- Dependencies: Generic socket layer, procfs/debugfs, HCI/L2CAP/SCO/MGMT init routines, optional LEDs and selftest hooks.
- Integration role: Central broker for Bluetooth protocol families. Protocol modules register per-protocol `create` ops; this file handles family registration, shared locking classes, receive/poll/ioctl helpers, `/proc/net` exposure, and subsystem init/exit ordering.
- Risks: `bt_sock_create()` only supports `init_net`; Bluetooth sockets are intentionally not namespaced here. Accept queue manipulation is lock-sensitive and carefully handles racing unlink/free cases. Init ordering matters because higher layers depend on HCI/L2CAP availability.
- Study notes: The protocol dispatch table `bt_proto[]` is runtime-extensible. `bt_sock_reclassify_lock()` assigns protocol-specific lockdep classes, which is important for avoiding false lock inversion reports across Bluetooth socket types.
