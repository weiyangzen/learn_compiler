# Research: sources/bpf-next/drivers/usb/gadget/udc/rzv2m_usb3drd.c

Source group: `group-003429-6c4613e27c75`
Grouped report: `Docs/researches/groups/group-003429-6c4613e27c75_research.md`

## `sources/bpf-next/drivers/usb/gadget/udc/rzv2m_usb3drd.c`
- Purpose: Small parent/companion driver for the RZ/V2M USB3 dual-role block, providing reset/mode control and populating child devices from DT.
- Important symbols/configuration: `struct rzv2m_usb3drd` comes from the exported header; `rzv2m_usb3drd_reset()` is the key exported helper and flips `PERI_CON`, `PERI_RST`, and `HOST_RST`; probe wires up `drd_irq`, MMIO, reset control, runtime PM, and `of_platform_populate()`.
- Dependencies: OF child-device population, runtime PM, reset controller API, and the shared public header `linux/usb/rzv2m_usb3drd.h`.
- Integration role: This driver is infrastructure for child host/peripheral drivers, especially `renesas_usb3.c`, which calls the exported reset helper and consumes the shared register base/IRQ through parent driver data.
- Risks: The exported reset helper does raw register twiddling with no local locking, so callers must serialize mode/reset changes; probe/remove sequencing assumes child devices are cleanly depopulated before reset assertion.
- Study notes: This file is intentionally thin. Its value is mainly in explaining why `renesas_usb3.c` has special RZ/V2M paths and uses parent-driver services instead of touching all DRD state directly.
