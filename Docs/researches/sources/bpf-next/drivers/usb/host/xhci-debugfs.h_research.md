# Research: sources/bpf-next/drivers/usb/host/xhci-debugfs.h

Source group: `group-003438-9fed31bf12f6`
Grouped report: `Docs/researches/groups/group-003438-9fed31bf12f6_research.md`

## `sources/bpf-next/drivers/usb/host/xhci-debugfs.h`
- Purpose: defines debugfs register offsets, naming helpers, and small private structs used by the debugfs implementation.
- Important symbols/config: `REG_*` offset constants, `dump_register()`, `struct xhci_regset`, `struct xhci_file_map`, `struct xhci_ep_priv`, `struct xhci_slot_priv`, and `CONFIG_DEBUG_FS` stubs.
- Dependencies: `linux/debugfs.h` and xHCI private types referenced through pointers.
- Integration role: shared metadata layer for `xhci-debugfs.c`; callers use it to build consistent register-set and per-slot/per-endpoint debugfs nodes.
- Risks/study notes: offset tables are effectively a hardware ABI mirror; mismatches here silently corrupt debug output rather than core behavior.
