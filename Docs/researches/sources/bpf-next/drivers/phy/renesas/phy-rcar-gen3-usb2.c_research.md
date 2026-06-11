# Research: sources/bpf-next/drivers/phy/renesas/phy-rcar-gen3-usb2.c

Source group: `group-002986-e5dc94e653f9`
Grouped report: `Docs/researches/groups/group-002986-e5dc94e653f9_research.md`

## `sources/bpf-next/drivers/phy/renesas/phy-rcar-gen3-usb2.c`
- Purpose: full Renesas Gen3/RZ USB2 PHY provider with up to four logical PHY handles (`NUM_OF_PHYS`) sharing one register block, plus OTG role switching, extcon notifications, VBUS control, runtime PM, reset handling, and some SoC-specific regulator integration.
- Important symbols/config: `struct rcar_gen3_chan` is the central device state; `struct rcar_gen3_phy` tracks per-exported PHY init/power flags; `struct rcar_gen3_phy_drv_data` gates variant behavior (`no_adp_ctrl`, `init_bus`, `utmi_ctrl`, `vblvl_ctrl`, `obint_enable_bits`). The `of_match` table selects SoC quirks such as RZ/G2L ID monitoring or RZ/V2H UTMI programming.
- Dependencies/integration: uses generic PHY, extcon, regulator, reset, mux, runtime PM, and DT `dr_mode` discovery via `of_usb_get_dr_mode_by_phy()`. Exposes a PHY provider through `rcar_gen3_phy_usb2_xlate()`, creates optional sysfs `role`, and optionally registers an internal `otg-vbus-regulator`.
- Risks/study notes: state is shared across all PHY instances, so correctness depends on `spinlock`-guarded register sequencing and the `initialized`/`powered` aggregate checks. OTG behavior is highly variant-specific and mixes IRQ-driven role detection with a sysfs override path; `role_store()` rejects no-op transitions rather than silently succeeding. `pm_runtime_get_noresume()` in IRQ plus deferred `work_struct` extcon updates avoids sleeping in hard paths, but subtle ordering bugs would affect role/VBUS state.
