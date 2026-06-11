# Research: sources/bpf-next/drivers/usb/gadget/udc/Makefile

Source group: `group-003421-772ad4e913cd`
Grouped report: `Docs/researches/groups/group-003421-772ad4e913cd_research.md`

## `sources/bpf-next/drivers/usb/gadget/udc/Makefile`
- Purpose: build manifest for UDC core and controller-specific objects.
- Important symbols/config: `udc-core-y := core.o trace.o`; `obj-$(CONFIG_USB_GADGET) += udc-core.o`; each `CONFIG_USB_*` maps to a UDC object or subdirectory, with a few multi-object aggregates like `fsl_usb2_udc-y := fsl_udc_core.o`.
- Dependencies/integration: mirrors Kconfig symbol names directly; subdirectories `aspeed-vhub/`, `bdc/`, and `cdns2/` are delegated builds.
- Risks: object naming is the ABI between Kconfig and the build; missing or mismatched `CONFIG_` symbols here would silently drop drivers from the build.
- Study notes: use alongside `udc/Kconfig` to map configuration selections to emitted modules/objects.
