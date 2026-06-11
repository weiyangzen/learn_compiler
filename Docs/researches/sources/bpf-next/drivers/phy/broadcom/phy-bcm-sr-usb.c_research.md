# Research: sources/bpf-next/drivers/phy/broadcom/phy-bcm-sr-usb.c

Source group: `group-002973-f2e77701081f`
Grouped report: `Docs/researches/groups/group-002973-f2e77701081f_research.md`

## `sources/bpf-next/drivers/phy/broadcom/phy-bcm-sr-usb.c`
- Purpose: Stingray USB PHY driver supporting either a combo HS+SS block or an HS-only block via different offset tables.
- Important symbols: `bcm_usb_phy_cfg` carries type/version/offset table. `bcm_usb_ss_phy_init()` programs suspend, seq-start, resetb, then polls lock; `bcm_usb_hs_phy_init()` toggles U2 PLL resetb and polls lock. `bcm_usb_phy_xlate()` returns either indexed combo PHYs or the single HS PHY.
- Dependencies: generic PHY API, MMIO, OF match data for `"brcm,sr-usb-combo-phy"` and `"brcm,sr-usb-hs-phy"`.
- Integration role: one platform device can publish two PHYs in combo mode: index 0 HS, index 1 SS. Reset support only does something meaningful for HS via `CORERDY`.
- Risks: register layouts are hardcoded by version and not runtime-validated. Combo provider stores an array in drvdata, so callers must pass valid phandle args. No power-off/clock management hooks are exposed.
- Study notes: offset-table abstraction is the core pattern here; the actual init logic is short once offsets and bit positions are selected.
