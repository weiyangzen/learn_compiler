# Research: sources/bpf-next/drivers/usb/Makefile

Source group: `group-003397-2040a6d3d30d`
Grouped report: `Docs/researches/groups/group-003397-2040a6d3d30d_research.md`

## `sources/bpf-next/drivers/usb/Makefile`
- Purpose: top-level build wiring for USB subsystem subdirectories.
- Important symbols/config: `obj-$(CONFIG_...) += .../` entries for `common`, `core`, `phy`, host-controller families, class/storage/image/serial/misc/atm/gadget/usbip/typec/roles.
- Dependencies/integration: mirrors the Kconfig split; some directories are built from multiple config paths, e.g. `host/` via both `CONFIG_USB_PCI` and specific HCD symbols, `cdns3/` via several CDNS-related configs.
- Risks/study notes: inclusion is coarse-grained at directory level, so per-directory Makefiles control finer object selection; `storage/` is built both for `CONFIG_USB_STORAGE` and unconditionally for `CONFIG_USB`, implying mixed core/driver content there.
