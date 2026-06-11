# Research: sources/bpf-next/drivers/phy/broadcom/phy-brcm-usb.c

Source group: `group-002974-715e234932e4`
Grouped report: `Docs/researches/groups/group-002974-715e234932e4_research.md`

## `sources/bpf-next/drivers/phy/broadcom/phy-brcm-usb.c`
- Purpose: platform driver that exposes Broadcom USB2/USB3 PHYs through the Linux generic PHY framework, wires clocks/IRQs/sysfs/PM, and delegates hardware sequencing to the init backend in `phy-brcm-usb-init.c`.
- Important symbols/configuration: `struct brcm_usb_phy_data` is the runtime hub; it owns `brcm_usb_init_params ini`, per-PHY state, three clocks, wake IRQ, init reference count, mutex, and PM notifier state. `match_chip_info` ties DT compatibles to backend init functions plus required/optional register windows.
- Dependencies: generic PHY framework, DT matching, platform resources, `brcmstb_get_family_id()/get_product_id()`, `syscon` regmap lookup, PM notifier, and system suspend hooks. `node_reg_names[]` defines named resource expectations, though `"crtl"` is spelled as in source.
- Integration role: `probe()` chooses chip-specific init ops, parses DT properties (`brcm,ipp`, `brcm,ioc`, `dr_mode`, `brcm,has-xhci`, `brcm,has-eohci`), maps MMIO regions, creates one or two PHY instances, initializes wake support/sysfs, and leaves hardware powered down until PHY consumers call `.init`.
- Runtime behavior: `brcm_usb_phy_init()` reference-counts shared block setup and then runs per-PHY `init_eohci` or `init_xhci`; `brcm_usb_phy_exit()` tears those down and disables clocks when the last user exits. Suspend/resume mirrors that logic and preserves wake capability.
- User-visible controls: sysfs exposes read-only `dr_mode` and, only for DRD mode, writable `dual_select` (`host`/`device`/`auto`) backed by backend `get_dual_select`/`set_dual_select`.
- Risks: clock enable/disable return values are mostly ignored after the first failure path, and the sysfs attribute array is mutated globally (`brcm_usb_phy_attrs[1] = NULL`), which is safe only if this driver is effectively singleton or single-policy. PM state also assumes consumers will not race `.init/.exit` against system suspend beyond the coarse `pm_active` check.
- Study notes: the key control path is `probe()` -> `brcm_usb_phy_dvr_init()` -> generic PHY `.init/.exit` callbacks. The file itself contains little PHY tuning; it is mostly orchestration.
