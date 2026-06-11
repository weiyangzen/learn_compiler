# Research: sources/bpf-next/drivers/usb/cdns3/Makefile

Source group: `group-003398-bd6298b1a645`
Grouped report: `Docs/researches/groups/group-003398-bd6298b1a645_research.md`

## `sources/bpf-next/drivers/usb/cdns3/Makefile`
- Purpose: object composition for Cadence USB drivers and wrappers.
- Important symbols/configuration:
  - `cdns-usb-common-y := core.o drd.o` is the shared DRD base.
  - `cdns3-y := cdns3-plat.o`; gadget support appends `cdns3-gadget.o cdns3-ep0.o`.
  - Tracing objects are added only when gadget support and `CONFIG_TRACING` are enabled.
  - Wrapper modules are standalone objects: `cdns3-pci-wrap.o`, `cdns3-ti.o`, `cdns3-imx.o`, `cdns3-starfive.o`.
  - CDNSP PCI gadget object is composed separately as `cdnsp-udc-pci-y`.
- Dependencies:
  - Uses `ifeq ($(CONFIG_USB),m)` to force shared/common pieces into modules when USB core itself is modular.
  - `CFLAGS_*trace.o := -I$(src)` ensures trace headers are found during generated trace compilation.
- Integration role:
  - Shows architectural split: common DRD core, platform wrapper, gadget layer, optional tracing, and wrapper-specific entrypoints.
- Risks:
  - Build logic is nontrivial for modular USB core; wrong assumptions about built-in vs module linkage will break symbol availability.
  - Trace objects are conditionally built only when gadget support exists.
- Study notes:
  - Use this file to map Kconfig symbols to concrete compilation units in this directory.
