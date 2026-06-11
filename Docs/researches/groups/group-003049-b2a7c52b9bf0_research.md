## `sources/bpf-next/drivers/pinctrl/renesas/pfc-r8a77990.c`

Purpose: SoC-specific pin controller description for Renesas R-Car E3 `r8a77990`, also reused for `r8a774c0`. It is almost entirely declarative: it encodes pin names, mux alternatives, module-select bits, pin groups/functions, drive-strength/bias/IO-voltage metadata, and exposes final `sh_pfc_soc_info` records consumed by the Renesas `sh_pfc` core.

Important symbols/configuration:
- `CFG_FLAGS`, `CPU_ALL_GP`, `CPU_ALL_NOGP` define baseline per-pin capabilities, including pull-up/down, selected IO voltage control, and drive-strength support.
- `GPSR*`, `IP*_*`, `MOD_SEL*_*`, plus `PINMUX_GPSR`, `PINMUX_IPSR`, `PINMUX_MOD_SELS`, model the hardware mux topology:
  - `GPSR` selects GPIO-vs-function mode.
  - `IPSR` tables enumerate alternate functions per bitfield.
  - `MOD_SEL0/1` encode extra selector registers, with `REV4`/`REV8` compensating for reversed hardware bit numbering.
- The enum block generates function IDs and mark IDs via macro re-expansion; `pinmux_data[]` then maps every mux choice to core-readable `PINMUX_*` entries.
- `pinmux_pins[]`, `pinmux_groups`, group-name arrays like `scif4_groups[]`, and `pinmux_functions` build the user-visible pinctrl groups/functions for peripherals such as AVB, SCIF/HSCIF, MSIOF, SDHI, SSI, VIN4/5, RPC/QSPI, USB, PWM, DU.
- `pinmux_config_regs[]`, `pinmux_drive_regs[]`, `pinmux_bias_regs[]`, `pinmux_ioctrl_regs[]` describe the actual register layout at fixed MMIO addresses.
- `r8a77990_pin_to_pocctrl()` maps only SD/SDIO bank pins and `PIN_VDDQ_AVB0` into POCCTRL registers for IO-voltage handling.
- `r8a77990_pfc_ops`, `r8a774c0_pinmux_info`, and `r8a77990_pinmux_info` are the integration endpoints exported to the driver core.

Dependencies/integration role:
- Depends on `sh_pfc.h` macros/types and generic helpers like `rcar_pinmux_get_bias` / `rcar_pinmux_set_bias`.
- This file is the SoC database layer between generic Renesas pinctrl code and hardware registers; board DTS pinctrl states ultimately resolve into these groups/functions/marks.
- `#ifdef CONFIG_PINCTRL_PFC_R8A77990` gates “automotive” extras (`drif0-3`, `mlb_3pin`). `r8a774c0` reuses only `.common` groups/functions.

Risks:
- High manual-table density: wrong pin number, wrong mark, or wrong `SEL_*` association silently misroutes peripherals.
- Shared-pin overlap is pervasive (`SCIF` vs `HSCIF`, `VIN` vs `DU`, `QSPI` vs `RPC`, etc.); correctness depends on consistent `IPSR` + `MOD_SEL` pairing.
- `groups = pinmux_groups.common` / `functions = pinmux_functions.common` with `nr_groups` and `nr_functions` extended by automotive counts assumes the `common` and `automotive` arrays are contiguous in the enclosing struct layout; that is intentional but subtle.
- `r8a77990_pin_to_pocctrl()` only handles a narrow pin subset; adding voltage-switchable pins would require updating both this function and the IOCTRL metadata.
- Bias/drive/POC tables must stay aligned with hardware bit positions; these are especially error-prone because comments are the main validation aid.

Study notes:
- Read this file as a layered pipeline: raw mux tables (`GPSR/IPSR/MOD_SEL`) -> generated IDs/marks -> peripheral pin groups -> exported SoC info.
- The repeated `*_pins[]` / `*_mux[]` arrays are the practical pinctrl API surface; they show exactly which pins each named function group consumes.
- VIN4/VIN5, DU, RPC/QSPI, and SCIF/HSCIF sections are the best places to study complex pin-sharing patterns.
- The bias, drive-strength, and IO-voltage sections near the end are as important as muxing; they control electrical behavior, not just function selection.
