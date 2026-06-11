# Research: sources/bpf-next/drivers/usb/host/xhci-histb.c

Source group: `group-003438-9fed31bf12f6`
Grouped report: `Docs/researches/groups/group-003438-9fed31bf12f6_research.md`

## `sources/bpf-next/drivers/usb/host/xhci-histb.c`
- Purpose: platform glue driver for HiSilicon STB xHCI controllers, handling clocks, reset, PHY/pipe register tuning, probe/remove, and suspend/resume.
- Important symbols: `struct xhci_hcd_histb`, `xhci_histb_config()`, `xhci_histb_host_enable()`/`_disable()`, `xhci_histb_probe()`, and the `xhci_histb_overrides.reset = xhci_histb_setup`.
- Dependencies: DT properties (`phys-names`, `usb2-lpm-disable`, `usb3-lpm-capable`, `imod-interval-ns`), common xHCI core setup, clocks/resets, runtime PM, and shared HCD creation.
- Integration role: owns SoC-specific bring-up before generic xHCI initialization; after setup it hands off to the standard primary/shared HCD path.
- Risks/study notes: probe fixes DMA to 32-bit, assumes named clocks/resets exist, and contains strict unwind ordering; PHY tuning is property-driven and writes magic register values; PM resume may re-enable clocks before generic `xhci_resume()`.
