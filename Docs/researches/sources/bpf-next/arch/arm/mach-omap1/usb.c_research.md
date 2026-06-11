# Research: sources/bpf-next/arch/arm/mach-omap1/usb.c

Source group: `group-000701-19a8d9004ff7`
Grouped report: `Docs/researches/groups/group-000701-19a8d9004ff7_research.md`

## `sources/bpf-next/arch/arm/mach-omap1/usb.c`
Purpose: board/platform USB glue for OMAP1 OTG, UDC, OHCI, and transceiver/pinmux setup. Important symbols: `omap1_usb_init()`, per-port `omap1_usb{0,1,2}_init()`, `omap_otg_init()`, static `udc_device`, `ohci_device`, optional `otg_device`, plus 1510 local-bus/MMU setup helpers. Dependencies/integration: depends on pinmux, OCPI enablement, clock/power registers, platform USB config callbacks, and build-time USB config options. Risks/study notes: behavior is heavily mode- and SoC-dependent, with many hardcoded electrical/pin assumptions. OMAP1510 OHCI requires special DMA address translation through the local bus MMU, which is one of the most hardware-specific integration points in this subset.
