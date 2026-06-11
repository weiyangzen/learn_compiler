# Research: sources/bpf-next/drivers/usb/phy/of.c

Source group: `group-003448-064503fa2656`
Grouped report: `Docs/researches/groups/group-003448-064503fa2656_research.md`

## `sources/bpf-next/drivers/usb/phy/of.c`
- Purpose: small OF helper translating DT `phy_type` strings into `enum usb_phy_interface`.
- Important symbols: `usbphy_modes[]`, `of_usb_get_phy_mode()`.
- Dependencies: OF property reading plus public USB OF headers.
- Integration role: shared helper for PHY/controller drivers that need to interpret `"phy_type"` in DT.
- Risks: unknown or missing strings silently map to `USBPHY_INTERFACE_MODE_UNKNOWN`; callers must treat that as a valid fallback state.
- Study notes: narrow utility file; no state, no side effects beyond lookup.
