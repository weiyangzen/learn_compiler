# Research: sources/bpf-next/drivers/usb/cdns3/cdns3-starfive.c

Source group: `group-003398-bd6298b1a645`
Grouped report: `Docs/researches/groups/group-003398-bd6298b1a645_research.md`

## `sources/bpf-next/drivers/usb/cdns3/cdns3-starfive.c`
- Purpose: StarFive SoC glue layer for Cadence USB, configuring syscon strap bits, clocks, resets, child-device population, and PM.
- Important symbols:
  - `struct cdns_starfive`: syscon regmap, reset array, bulk clocks, and syscon offset for USB mode control.
  - `cdns_mode_init()`: programs syscon bits for PLL/refclk/suspend bypass and straps host vs peripheral mode based on `usb_get_dr_mode()`.
  - `cdns_clk_rst_init()/deinit()`: bulk clock enable and reset deassert/assert sequencing.
- Dependencies:
  - Uses `syscon_regmap_lookup_by_phandle_args`, bulk clocks, reset-controller API, OF child population, and `core.h`.
- Integration role:
  - Prepares SoC-level mode/clock/reset state, then populates the generic Cadence child device from DT.
- Risks:
  - Only host and peripheral modes are explicitly handled; default case leaves strap programming unchanged.
  - Mode is configured once at probe based on DT-reported `dr_mode`; there is no visible dynamic DRD switching in this wrapper.
- Study notes:
  - This wrapper is simpler than i.MX/TI: it mostly handles strap bits plus clocks/resets.
  - The single phandle argument `starfive,stg-syscon` supplies the syscon register offset used for USB mode programming.
