# Research: sources/bpf-next/drivers/usb/phy/phy-generic.h

Source group: `group-003448-064503fa2656`
Grouped report: `Docs/researches/groups/group-003448-064503fa2656_research.md`

## `sources/bpf-next/drivers/usb/phy/phy-generic.h`
- Purpose: private struct and helper declarations for the generic USB PHY implementation.
- Important symbols: `struct usb_phy_generic`, `usb_gen_phy_init`, `usb_gen_phy_shutdown`, `usb_phy_gen_create_phy`.
- Dependencies: wraps `struct usb_phy` with optional GPIO/regulator/clock fields.
- Integration role: used by `phy-generic.c`, `phy-am335x.c`, and `phy-keystone.c`.
- Risks: consumers depend on the exact embedded layout because they store it as a member and pass it to helper functions.
- Study notes: small header; the embedded `struct usb_phy` pattern is the key design choice.
