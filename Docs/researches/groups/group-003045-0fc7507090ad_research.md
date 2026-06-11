## `sources/bpf-next/drivers/pinctrl/renesas/pfc-r8a77951.c`
Purpose: declarative pin-controller description for the Renesas R-Car `r8a77951` PFC block, plus a compatible `r8a774e1` variant. The file defines the SoC’s pin/function universe, register layouts, mux alternatives, drive-strength/bias/IO-voltage capabilities, pin groups, and exported `sh_pfc_soc_info` descriptors consumed by the Renesas `sh_pfc` core.

Important symbols/configuration:
- `CFG_FLAGS` enables per-pin drive strength and pull-up/down controls; selected GP3/GP4 pins also get `SH_PFC_PIN_CFG_IO_VOLTAGE_18_33` in `CPU_ALL_GP`.
- `CPU_ALL_GP` / `CPU_ALL_NOGP` declare GPIO-backed and non-GPIO pins, feeding the enum/data/pin tables.
- `GPSR*`, `IP*_*`, `MOD_SEL*` macros encode the hardware mux space:
  - `GPSR*` selects GPIO-vs-function ownership.
  - `IPSR*` selects one of many alternate functions per pin field.
  - `MOD_SEL*` adds higher-level selector bits needed by multiplexed peripherals like `MSIOF*`, `SCIF*`, `DRIF*`, `TSIF*`, `SSI*`, `FM`, etc.
- `pinmux_data[]` is the core binding table from marks/functions/selectors to encoded mux data; it uses helper forms like `PINMUX_IPSR_GPSR`, `PINMUX_IPSR_MSEL`, `PINMUX_IPSR_PHYS`, and includes static non-muxable pins at the end.
- `pinmux_pins[]`, `pinmux_groups`, and `pinmux_functions` define the externally visible pinctrl groups/functions. `common` covers general peripherals; `automotive` adds `drif0..3` and `mlb_3pin` behind `CONFIG_PINCTRL_PFC_R8A77951`.
- `pinmux_config_regs[]`, `pinmux_drive_regs[]`, `pinmux_bias_regs[]`, and `pinmux_ioctrl_regs[]` map the actual MMIO programming model (`GPSR`, `IPSR`, `MOD_SEL`, drive control, pull-up/down enable/direction, POC/TDSEL).
- `r8a77951_pin_to_pocctrl()` is the only real logic: it maps only GP3[0:11] and GP4[0:17] into `POCCTRL` bit positions; other pins return `-EINVAL`.
- Exported integration points:
  - `r8a774e1_pinmux_info` uses only `common` groups/functions.
  - `r8a77951_pinmux_info` extends counts to include `automotive` entries while still pointing at `pinmux_groups.common` / `pinmux_functions.common`, relying on contiguous struct layout.

Dependencies/integration role:
- Depends directly on `sh_pfc.h` macro machinery and `rcar_pinmux_get_bias` / `rcar_pinmux_set_bias` callbacks.
- Integrates with Linux pinctrl by supplying a fully populated `struct sh_pfc_soc_info`.
- Acts as the ABI-like source of truth for board DTS pinmux selections: group/function names such as `scif4_data_c`, `vin4_data24_a`, `qspi0_data4`, `audio_clkout3_b` must match what higher layers request.

Risks:
- This is heavily macro-driven and hand-synchronized; inconsistencies between `GPSR/IPSR/MOD_SEL` macros, `pinmux_data[]`, group arrays, and function arrays are easy to introduce and hard to review.
- Many pins are reused across unrelated groups; conflicts are expected at runtime but mistakes in selector choice can silently route the wrong peripheral.
- Conditional automotive support is subtle: counts span both `common` and `automotive` arrays via contiguous memory assumptions. Any future layout change would break that pattern.
- Deprecated aliasing exists (`avb_mdc` alias to `avb_mdio`), so downstream users should prefer the non-deprecated names.
- `r8a77951_pin_to_pocctrl()` only covers a subset of pins for POC voltage control; callers must tolerate `-EINVAL`.

Study notes:
- Read this file in layers: enum/data generation macros first, then `pinmux_data[]`, then pin groups/functions, then register tables.
- Peripheral definitions follow a consistent pattern: `*_pins[]`, `*_mux[]`, group registration in `pinmux_groups`, string list in `*_groups[]`, then function registration in `pinmux_functions`.
- The file is mostly declarative; correctness depends more on table coherence than on algorithmic behavior.
- Good focal points for verification are shared-pin peripherals (`SCIF/HSCIF/MSIOF`, `VIN4/VIN5/DU`, `SDHI/NF`, `SSI/AUDIO/FM/DRIF`) because they exercise both `IPSR` choices and `MOD_SEL` selectors.
