# Research: sources/bpf-next/drivers/usb/phy/phy-mv-usb.h

Source group: `group-003448-064503fa2656`
Grouped report: `Docs/researches/groups/group-003448-064503fa2656_research.md`

## `sources/bpf-next/drivers/usb/phy/phy-mv-usb.h`
- Purpose: Marvell OTG controller private header with register bits, OTG timer constants, and driver-private structs.
- Important symbols: `struct mv_otg_ctrl`, `struct mv_otg_regs`, `struct mv_otg`, OTGSC/USBCMD bit masks, `enum mv_otg_timer`.
- Dependencies: intended for a Marvell OTG implementation not included in this prompt subset.
- Integration role: defines controller register layout and state fields for an OTG FSM implementation elsewhere.
- Risks: because the implementation file is absent here, only the ABI surface is visible; do not assume how these fields are consumed.
- Study notes: useful mainly for comparing with the Freescale header; both model classic dual-role controller OTG state and timers.
