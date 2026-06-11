# Research: sources/bpf-next/net/bluetooth/hci_sysfs.c

Source group: `group-004033-743e287887f6`
Grouped report: `Docs/researches/groups/group-004033-743e287887f6_research.md`

## `sources/bpf-next/net/bluetooth/hci_sysfs.c`
This file exposes HCI hosts and HCI connections as kernel devices under a `bluetooth` class.

- Purpose: initialize/register sysfs-visible `struct device` objects for `hci_dev` and `hci_conn`, including cleanup semantics.
- Important symbols:
  - Class/type definitions: `bt_class`, `bt_host`, `bt_link`.
  - Connection lifecycle: `hci_conn_init_sysfs`, `hci_conn_add_sysfs`, `hci_conn_del_sysfs`.
  - Host lifecycle: `hci_init_sysfs`, `bt_host_release`, `reset_store`.
  - Module init/exit: `bt_sysfs_init`, `bt_sysfs_cleanup`.
- Dependencies/config:
  - Depends on Linux driver core and Bluetooth core object conversion helpers (`to_hci_dev`, `to_hci_conn`).
  - Exposes a writable `reset` sysfs attribute that forwards to `hdev->reset` if implemented.
- Integration role: bridges Bluetooth core objects into the standard device model so userspace and other kernel subsystems can inspect and parent child devices correctly.
- Risks:
  - Release behavior differs for unregister vs normal free on `hci_dev`; correctness depends on `HCI_UNREGISTER`.
  - `hci_conn_del_sysfs` reparents children to `NULL` before unregistering, so device hierarchy expectations matter.
- Study notes:
  - This is a device-model shim, not protocol logic.
  - Follow ownership through `device_initialize`, `device_add`, `device_unregister`, and release callbacks.
