# Research: sources/bpf-next/drivers/nfc/virtual_ncidev.c

Source group: `group-002927-e3fc32b167fe`
Grouped report: `Docs/researches/groups/group-002927-e3fc32b167fe_research.md`

## `sources/bpf-next/drivers/nfc/virtual_ncidev.c`
Implements a virtual NCI device backed by a misc character device. It simulates an NFC controller by bridging user space reads/writes to the kernel NCI core.

Important symbols/configuration:
- `struct virtual_nci_dev` stores the `nci_dev`, a mutex, one buffered outbound SKB, waitqueue, and `running` flag.
- `virtual_nci_ops` exposes `.open`, `.close`, `.send` to the NCI core.
- Character device methods:
  - `virtual_ncidev_read()` drains the pending `send_buff` from kernel to userspace.
  - `virtual_ncidev_write()` injects user-provided bytes into `nci_recv_frame()`.
  - `virtual_ncidev_ioctl()` returns the NCI device index via `IOCTL_GET_NCIDEV_IDX`.
- `module_misc_device(miscdev)` registers `/dev/virtual_nci`.

Dependencies/integration:
- Integrates with `net/nfc/nci_core`.
- Simulates controller transport entirely in software; no bus or hardware resources.

Risks:
- `virtual_nci_send()` returns `-1` instead of a conventional errno like `-EBUSY`/`-EINVAL`.
- Only one outstanding `send_buff` is supported; additional sends are rejected.
- `wait_event_interruptible()` waits only on `send_buff`, not `running`; close/read interaction is minimal.

Study notes:
- This is useful as a harness for NCI stack testing and userspace NFC tooling without hardware.
- The misc file lifecycle allocates/registers a fresh NCI device per open.
