# Research: sources/bpf-next/drivers/bluetooth/hci_vhci.c

Source group: `group-001076-254c3f45bf81`
Grouped report: `Docs/researches/groups/group-001076-254c3f45bf81_research.md`

## `sources/bpf-next/drivers/bluetooth/hci_vhci.c`
- Purpose: virtual HCI misc device (`/dev/vhci`) that lets userspace emulate a Bluetooth controller by exchanging raw HCI packets with the kernel.
- Important symbols/config: `struct vhci_data`; `vhci_create_device()` creates/registers an `HCI_VIRTUAL` controller from a vendor opcode; debugfs knobs `force_suspend`, `force_wakeup`, optional `msft_opcode`, `aosp_capable`, and `force_devcoredump`; `vhci_read/write/poll` implement the userspace transport.
- Dependencies/integration: integrates directly with `hci_core`, miscdevice, debugfs, workqueues, and devcoredump; setup propagates optional Microsoft/AOSP extension state into `hdev`.
- Risks/study notes: userspace protocol is simple but strict: first byte is packet type, vendor packet path is special controller creation, and `open_timeout` auto-creates a device after 1 second; good file to study HCI core expectations without real hardware complexity.
