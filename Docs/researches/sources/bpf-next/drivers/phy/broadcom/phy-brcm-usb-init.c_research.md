# Research: sources/bpf-next/drivers/phy/broadcom/phy-brcm-usb-init.c

Source group: `group-002974-715e234932e4`
Grouped report: `Docs/researches/groups/group-002974-715e234932e4_research.md`

## `sources/bpf-next/drivers/phy/broadcom/phy-brcm-usb-init.c`
- Purpose: Broadcom STB USB PHY bring-up/shutdown logic for multiple SoC families, split into common, EHCI/OHCI, and XHCI phases plus suspend/resume-sensitive workarounds.
- Important symbols/configuration: `enum brcm_family_type`, `id_to_type_table[]`, and `usb_reg_bits_map_table[][]` are the core family-selection mechanism. They translate chip IDs into per-family register-bit availability so common code can call `USB_CTRL_*_FAMILY()` without hardcoding every variant.
- Hardware programming flow: low-level helpers `usb_ctrl_set_family()` / `usb_ctrl_unset_family()` and MDIO accessors `brcmusb_usb_mdio_read()` / `brcmusb_usb_mdio_write()` drive register sequences. Most PHY tuning is encoded as fixed register writes with required `udelay/usleep_range/msleep` timing.
- Integration role: exports `brcm_usb_dvr_init_4908()` and `brcm_usb_dvr_init_7445()` that populate `brcm_usb_init_params` with family name, selector map, and the `bcm7445_ops` vtable. The main driver later calls the installed ops for probe, init, suspend, resume, and DRD mode switching.
- Key behavior: `usb_init_common()` powers the block up, clears wake state, applies USB2/USB3 analog workarounds, configures memory-controller access and dual-role mode; `usb_init_eohci()` handles endian and USB2 host quirks; `usb_init_xhci()` starts USB3 PLL/PHY and deasserts host reset.
- Risks: almost all tuning is magic-number register programming keyed by family/revision; a wrong `family_id` mapping or missing selector bit silently changes reset/power behavior. The code also depends on exact timing and side effects of writes to undocumented hardware fields, so refactors are high-risk even if control flow looks simple.
- Study notes: the most useful reading order is `get_family_type()` -> `usb_reg_bits_map_table` -> `usb_init_common/eohci/xhci`. `brcmusb_usb3_pll_54mhz()` and `brcmusb_memc_fix()` are good examples of revision/product-specific errata handling.
