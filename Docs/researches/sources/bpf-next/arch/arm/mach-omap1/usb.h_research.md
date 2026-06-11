# Research: sources/bpf-next/arch/arm/mach-omap1/usb.h

Source group: `group-000701-19a8d9004ff7`
Grouped report: `Docs/researches/groups/group-000701-19a8d9004ff7_research.md`

## `sources/bpf-next/arch/arm/mach-omap1/usb.h`
Purpose: small USB glue header exposing `omap1_usb_init()` and OHCI base constants. Important symbols: `is_usb0_device(config)`, `OMAP1_OHCI_BASE`, `OMAP_OHCI_BASE`. Dependencies/integration: wraps platform-data headers and conditionally compiles to a no-op when USB support is absent. Risks/study notes: `is_usb0_device()` is config-based, not runtime-mode-based, which the header comment already calls out as a simplification.
