## `sources/bpf-next/drivers/pinctrl/renesas/pfc-r8a7791.c`

- Purpose: table-driven pin controller description for the Renesas R-Car Gen2 PFC block used by `r8a7791`, `r8a7793`, `r8a7743`, and `r8a7744`. It defines pins, mux alternatives, pin groups, functions, register layouts, pull-up/down mappings, and per-SoC exported `sh_pfc_soc_info`.

- Core structure:
  - `CPU_ALL_GP` / `CPU_ALL_NOGP` declare GPIO-backed and non-GPIO pins with per-pin capabilities. Bank `GP6[0..23]` is marked with `SH_PFC_PIN_CFG_IO_VOLTAGE_18_33`, matching the comment about SD-capable dual-voltage pins.
  - Large `enum` blocks generate symbolic IDs for GPIO data pins, mux functions (`FN_*`), and user-visible marks (`*_MARK`).
  - `pinmux_data[]` is the central mux database: it links IPSR/GPSR fields to concrete functions and `SEL_*` module-select settings using `PINMUX_IPSR_GPSR` and `PINMUX_IPSR_MSEL`.
  - `pinmux_pins[]` materializes the declared pins for the SH PFC core.

- Important configuration/data tables:
  - Peripheral pin groups are defined as paired `*_pins[]` / `*_mux[]` arrays, then collected into `pinmux_groups`.
  - Function-to-group bindings are declared via `*_groups[]` string arrays and collected into `pinmux_functions`.
  - `pinmux_config_regs[]` describes the hardware register map for `GPSR*`, `IPSR*`, and `MOD_SEL*` registers, including bitfield widths and valid alternatives. Hardcoded MMIO addresses like `0xE6060020` and `0xE6060090` are the hardware ABI for the pinmux driver.
  - `pinmux_bias_regs[]` maps pull-up/down control registers (`PUPR0`..`PUPR7`) to individual pins.
  - `r8a7791_pin_to_pocctrl()` exposes POCCTRL handling only for `GP6[0..23]`, returning register `0xe606008c` and reversed bit numbering.

- Dependencies and integration:
  - Depends on `sh_pfc.h` macro infrastructure and the Renesas SH PFC core helpers such as `rcar_pinmux_get_bias` / `rcar_pinmux_set_bias`.
  - Compile-time feature gating:
    - `CONFIG_PINCTRL_PFC_R8A7791` or `CONFIG_PINCTRL_PFC_R8A7793` enables the automotive-only ADI and MLB groups/functions.
    - Separate `const struct sh_pfc_soc_info` exports are provided for each supported SoC config.
  - Integration point is the exported `*_pinmux_info` objects, which the generic Renesas pinctrl driver consumes to register the SoC-specific mux database.

- Notable symbols and patterns:
  - `pinmux_groups.common[346]` and optional `automotive[9]`; `pinmux_functions.common[58]` and optional `automotive[2]`.
  - `SH_PFC_PIN_GROUP_ALIAS(hscif1_data_e, hscif1_data_c)` reuses one physical definition under a second group name.
  - Backward-compatibility is preserved in `can0_groups[]` and `can1_groups[]`, which still include clock groups, while newer designs should use `can_clk`.

- Risks / maintenance traps:
  - This file is almost entirely declarative, so correctness depends on exact table consistency; a one-entry shift can silently remap unrelated pins.
  - Many peripherals share pins across variants (`A*`, `SCIF*`, `MSIOF*`, `VIN*`, `DU*`), so `SEL_*` and IPSR alternatives must stay synchronized.
  - The SoC export blocks point `.groups = pinmux_groups.common` and then increase `.nr_groups` to include automotive entries for some SoCs; likewise for `.functions`. That assumes `common` and `automotive` arrays are laid out contiguously inside the enclosing struct.
  - Bias register comments use legacy labels like `SD3_*` for pins that elsewhere are named `SD2_*`; this is documentation noise but easy to misread during bring-up.

- Study notes:
  - Read from bottom up: exported `*_pinmux_info` -> `pinmux_functions` / `pinmux_groups` -> individual `*_pins[]` / `*_mux[]` -> `pinmux_data[]` -> `pinmux_config_regs[]`.
  - For any peripheral, the practical path is: function name -> `*_groups[]` -> group arrays -> `*_MARK` names -> IPSR/GPSR entries -> `MOD_SEL*` selector dependencies.
  - If debugging voltage switching or SD/MMC issues, `CPU_ALL_GP`, `r8a7791_pin_to_pocctrl()`, and the GP6 bias/POC-related entries are the highest-value parts to inspect first.
