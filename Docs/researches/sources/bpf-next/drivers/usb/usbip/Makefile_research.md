# Research: sources/bpf-next/drivers/usb/usbip/Makefile

Source group: `group-003466-0a7c709ecda3`
Grouped report: `Docs/researches/groups/group-003466-0a7c709ecda3_research.md`

## `sources/bpf-next/drivers/usb/usbip/Makefile`
- Purpose: object composition for USB/IP subsystems.
- Important symbols/configuration: `ccflags-$(CONFIG_USBIP_DEBUG) := -DDEBUG`; `usbip-core-y`, `vhci-hcd-y`, `usbip-host-y`, and `usbip-vudc-y` define per-module object lists.
- Dependencies: directly mirrors `Kconfig` symbols.
- Integration role: maps the codebase split into core transport/event code, client-side VHCI, server-side host stub, and virtual gadget controller.
- Risks: debug builds alter `pr_fmt` behavior in `usbip_common.h`; link order matters for per-module init/exit composition.
- Study notes: host exporter module is `usbip-host`, client is `vhci-hcd`, gadget side is `usbip-vudc`.
