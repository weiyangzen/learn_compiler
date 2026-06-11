# Research: sources/bpf-next/drivers/phy/allwinner/phy-sun4i-usb.c

Source group: `group-002972-75f519044d10`
Grouped report: `Docs/researches/groups/group-002972-75f519044d10_research.md`

## `sources/bpf-next/drivers/phy/allwinner/phy-sun4i-usb.c`
- Purpose: multi-generation Allwinner USB2 PHY driver handling up to four PHY instances, OTG mode on PHY0, VBUS control, extcon notifications, GPIO/power-supply based cable detection, and SoC-specific tuning.
- Important symbols/config: `struct sun4i_usb_phy_cfg` encodes SoC quirks such as `phyctl_offset`, `disc_thresh`, `dedicated_clocks`, `hsic_index`, `phy0_dual_route`, `needs_phy2_siddq`, `siddq_in_base`, and `missing_phys`. `struct sun4i_usb_phy_data` aggregates per-PHY clocks/resets/regulators plus PHY0 detection state and delayed work.
- Core logic: `sun4i_usb_phy_write()` bit-bangs PHY private control registers through a shared `phyctl` register under spinlock. Init sequences enable clocks/resets, apply SoC-specific SIDDQ/passby/tuning settings, and for PHY0 enable DP/DM and ID pullups. Detection work scans ID/VBUS sources, updates force bits in `REG_ISCR`, toggles extcon states, optionally reroutes OTG traffic, and polls when interrupts are unreliable.
- Integration role: exposes generic PHY ops (`init/exit/power_on/power_off/set_mode`), registers an extcon device for `EXTCON_USB` and `EXTCON_USB_HOST`, and registers an OF PHY provider with indexed translation that skips `missing_phys`.
- Dependencies: clocks, resets, regulators, GPIO descriptors, power_supply notifiers, extcon, delayed work, OTG mode from DT, optional PMU windows per PHY, and exported helper `sun4i_usb_phy_set_squelch_detect()`.
- Risks/study notes: PHY0 behavior is complex and asynchronous; correctness depends on delayed-work rescan timing and mutex-protected interaction with users changing `dr_mode`. There is a subtle branch in the `needs_phy2_siddq` path that disables `phy->clk2` after enabling `phy2->clk2`, which is worth code-review attention. This file is the main policy hub for numerous Allwinner USB2 variants.
