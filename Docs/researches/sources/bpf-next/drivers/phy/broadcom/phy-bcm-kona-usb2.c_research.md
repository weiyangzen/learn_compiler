# Research: sources/bpf-next/drivers/phy/broadcom/phy-bcm-kona-usb2.c

Source group: `group-002973-f2e77701081f`
Grouped report: `Docs/researches/groups/group-002973-f2e77701081f_research.md`

## `sources/bpf-next/drivers/phy/broadcom/phy-bcm-kona-usb2.c`
- Purpose: minimal Kona USB2 PHY driver performing OTG power sequencing and a short soft-reset dance.
- Important symbols: `bcm_kona_usb_phy_power()` manipulates `OTGCTL` reset/power bits; `bcm_kona_usb_phy_init()` toggles `P1CTL_SOFT_RESET` with a 2 ms hold.
- Dependencies: simple MMIO and generic PHY API; compatible is `"brcm,kona-usb2-phy"`.
- Integration role: standalone UTMI PHY with bus width fixed to 8 bits.
- Risks: no clocks, regulators, or reset controls are modeled, so platform integration must already supply a usable register block/clocking. No mode switching support.
- Study notes: this file is intentionally tiny; the only substantive state machine is in the reset ordering around `OTGCTL` and `P1CTL`.
