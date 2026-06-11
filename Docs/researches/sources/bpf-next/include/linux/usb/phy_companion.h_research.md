# Research: sources/bpf-next/include/linux/usb/phy_companion.h

Source group: `group-003821-2716c2542ffc`
Grouped report: `Docs/researches/groups/group-003821-2716c2542ffc_research.md`

## `sources/bpf-next/include/linux/usb/phy_companion.h`
- Purpose: very small abstraction for a PHY “companion” that handles VBUS and SRP-related comparator functionality.
- Important symbols: `struct phy_companion` with `set_vbus()` and `start_srp()` callbacks.
- Dependencies/integration: includes `otg.h`; intended for drivers that split USB PHY/transceiver duties across multiple blocks.
- Risks/study notes: interface is intentionally tiny and does not model lifetime/state; all policy remains in higher layers.
