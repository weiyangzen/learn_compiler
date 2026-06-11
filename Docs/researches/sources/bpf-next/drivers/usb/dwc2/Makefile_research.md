# Research: sources/bpf-next/drivers/usb/dwc2/Makefile

Source group: `group-003406-a66a9fd6335f`
Grouped report: `Docs/researches/groups/group-003406-a66a9fd6335f_research.md`

## `sources/bpf-next/drivers/usb/dwc2/Makefile`
Purpose: maps Kconfig selections to the DWC2 object graph.

Important symbols/configuration:
- `ccflags-$(CONFIG_USB_DWC2_DEBUG) += -DDEBUG`
- `ccflags-$(CONFIG_USB_DWC2_VERBOSE) += -DVERBOSE_DEBUG`
- Core aggregate object `dwc2.o` always includes `core.o core_intr.o platform.o drd.o params.o`.
- Host-capable builds add `hcd.o hcd_intr.o hcd_queue.o hcd_ddma.o`.
- Peripheral-capable builds add `gadget.o`.
- `debugfs.o` is included whenever `CONFIG_DEBUG_FS` is non-empty.
- `dwc2_pci.o` is a separate wrapper object from `pci.o` under `CONFIG_USB_DWC2_PCI`.

Dependencies/integration:
- Confirms `drd.o` is always compiled as part of the core driver, even when final behavior may be constrained by `dr_mode` and properties.
- The compile-time `DEBUG` macro controls register dump functions in `core.c`.

Risks:
- Because `drd.o` is always present, runtime/property gating matters; code presence does not imply platform use.
- `CONFIG_DEBUG_FS` adds significant register/debug surfacing, which can affect exposure and maintenance burden.

Study notes:
- This file is the quickest way to map features to translation units before drilling into code.
- The host/peripheral split in the Makefile matches the large `#if IS_ENABLED(...)` partitions in `core.h`.
