# Research: sources/bpf-next/drivers/pinctrl/realtek/pinctrl-rtd1319d.c

Source group: `group-003036-a8d1152c9cd9`
Grouped report: `Docs/researches/groups/group-003036-a8d1152c9cd9_research.md`

## `sources/bpf-next/drivers/pinctrl/realtek/pinctrl-rtd1319d.c`

- Purpose: equivalent ISO pinctrl description for RTD1319D, with a broader feature set than RTD1315E. It defines the SoC-specific pin namespace and the register/value mappings the shared Realtek pinctrl driver needs.
- Important symbols/configuration:
  - `enum rtd13xxd_iso_pins` and `rtd1319d_iso_pins[]` define the pin index/name surface, including extra smart-card/test/debug related pins compared with RTD1315E.
  - `rtd1319d_pin_functions[]` adds functions like `tp0/tp1`, `sc0/sc1` plus `sc*_data*` routing selectors, `sdio`, `qam_agc_if*`, `vfd`, and `secpu_ejtag_*`.
  - `rtd1319d_iso_muxes[]` contains the hardware truth table. Notable special selector registers are:
    - `0x120` for UART/GSPI/width/SF/trace/AUCPU/ACPU/VCPU/SCPU/DMIC locators.
    - `0x124` for `EJTAG_SECPU_LOC`.
    - `0x128` for VTC/TDM/AI/SPDIF location control.
    - `0x12c` for HIF enable routing.
    - `0x188` for `SC0_LOC` and `SC1_LOC` data-lane selection.
  - `rtd1319d_iso_configs[]` and `rtd1319d_iso_sconfigs[]` assign pull/drive/schmitt-like settings to selected pads.
  - `rtd1319d_iso_pinctrl_desc` is the descriptor passed to `rtd_pinctrl_probe()`.
- Dependencies/integration role:
  - Same stack as the other files: Linux pinctrl/platform/OF infrastructure plus `pinctrl-rtd.h`.
  - Bound by `compatible = "realtek,rtd1319d-pinctrl"` and exported to the shared core through a single probe call.
  - `MODULE_DEVICE_TABLE(of, ...)` is present, so modalias-based module autoloading should work.
- Risks:
  - The smart-card routing is split between normal pad muxing (`sc0`, `sc1`) and separate selector pseudo-pins (`sc0_loc`, `sc1_loc`); DTS authors must configure both correctly.
  - Dense reuse of `gpio_32`-`gpio_35`, `hif_*`, and `gpio_57`-`gpio_64` for SD/audio/EJTAG/test-point functions makes conflict bugs likely.
  - `rtd1319d_iso_muxes[]` explicitly sets `[RTD1319D_ISO_TESTMODE] = {0}` instead of a real mux entry, so testmode is config-visible but not function-muxed here.
  - As in RTD1315E, some special pins are declared/configured without appearing in `rtd1319d_pin_groups[]`, implying config-only treatment that depends on shared-core behavior.
- Study notes:
  - Compared with RTD1315E, this variant extends the ISO controller into more manufacturing/debug and peripheral-routing territory.
  - The `*_LOC` pseudo-pins are the conceptual key: they are not payload pads, but control bits that choose which real pad cluster a peripheral uses.
