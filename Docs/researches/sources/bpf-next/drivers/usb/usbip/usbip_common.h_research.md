# Research: sources/bpf-next/drivers/usb/usbip/usbip_common.h

Source group: `group-003466-0a7c709ecda3`
Grouped report: `Docs/researches/groups/group-003466-0a7c709ecda3_research.md`

## `sources/bpf-next/drivers/usb/usbip/usbip_common.h`
- Purpose: shared protocol definitions, debug macros, event bits, and common structure declarations for all USB/IP roles.
- Important symbols: packet headers (`usbip_header_*`), `USBIP_CMD_*` / `RET_*`, `USBIP_MAX_ISO_PACKETS`, `struct usbip_device`, event masks for stub/VHCI/VUDC, debug flag bits/macros, KCOV helpers.
- Dependencies: USB core, networking, `uapi/linux/usbip.h`, optional KCOV.
- Integration role: central ABI-like header for in-kernel USB/IP modules; many constants directly shape wire parsing and sysfs-visible state.
- Risks: `struct usbip_device` is shared by three roles and couples socket, thread, event, and sysfs-lock state, so misuse can cross-impact shutdown/reset logic; event masks are role-specific despite sharing low-level bits.
- Study notes: `kthread_get_run()` helper packages thread creation plus `get_task_struct()`/wake-up; KCOV hooks allow remote coverage tracking around RX loops.
