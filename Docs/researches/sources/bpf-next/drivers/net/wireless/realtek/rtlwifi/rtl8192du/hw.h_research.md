# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192du/hw.h

Source group: `group-002868-703b851e64a7`
Grouped report: `Docs/researches/groups/group-002868-703b851e64a7_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192du/hw.h`
- Purpose: public hardware-control declarations for the USB 8192DU variant.
- Important symbols/config: init/shutdown hooks, HW register get/set wrappers, network-type/BSSID/beacon operations, interrupt stubs, and `rtl92du_linked_set_reg`.
- Dependencies: consumed by `sw.c`-style module glue and other local units.
- Integration role: defines the HAL-facing hardware API surface.
- Risks: none in the header; the complexity sits behind the implementations.
- Study notes: good checklist of the per-device hooks that differ from the PCI variant.
