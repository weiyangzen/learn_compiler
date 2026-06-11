## `sources/bpf-next/drivers/pinctrl/renesas/pfc-r8a7792.c`

Defines the pin-function controller description for the Renesas R-Car V2H / `r8a7792` SoC inside the Linux `sh_pfc` pinctrl framework. The file is almost entirely declarative: it enumerates pins, mux function IDs, named pin groups, peripheral-level function groupings, register layouts, and bias-control mappings, then exports them through `r8a7792_pinmux_info`.

Key symbols and configuration:
- `CPU_ALL_GP` and `CPU_ALL_NOGP` describe the SoC-wide GPIO and non-GPIO pin inventory, including default pull-up/down capabilities.
- The large `enum` block assigns stable IDs for raw pin data, function selectors (`FN_*`), and mux marks (`*_MARK`). These IDs back every later table.
- `pinmux_data[]` maps logical functions to GPSR/IPSR selections via macros such as `PINMUX_SINGLE`, `PINMUX_IPSR_GPSR`, and `PINMUX_IPSR_MSEL`; this is the core mux-routing table.
- `pinmux_pins[]` materializes all GPIO-capable and non-GPIO pins into `struct sh_pfc_pin`.
- Peripheral pin groups are declared as `*_pins[]` and `*_mux[]` pairs, then aggregated in `pinmux_groups[]`; examples include AVB Ethernet, CAN, DU display, LBSC, MSIOF, QSPI, SCIF, SDHI, and VIN0-5 camera input buses.
- Higher-level `*_groups[]` string arrays define which named groups implement each logical function, and `pinmux_functions[]` exposes them to the framework.
- `pinmux_config_regs[]` describes the hardware mux registers (`GPSR0-11`, `IPSR0-7`) with bit widths and alternate-function encodings. `PINMUX_CFG_REG_VAR` is used where fields vary in size.
- `pinmux_bias_regs[]` maps pull-up/pull-down control registers (`PUPR0-12`) to individual pins, including special handling for non-GPIO JTAG/debug pins.
- `r8a7792_pfc_ops` wires in generic bias helpers, and `r8a7792_pinmux_info` is the exported SoC descriptor tying together all arrays plus `unlock_reg = 0xe6060000` (`PMMR`).

Dependencies and integration role:
- Depends on `sh_pfc.h` for nearly all macros, data structures, and helper declarations, and on the generic Renesas bias helpers `rcar_pinmux_get_bias` / `rcar_pinmux_set_bias`.
- Integrates as one SoC-specific backend consumed by the shared Renesas `pinctrl`/`gpio` driver stack; board code or device tree pinctrl states eventually select from these groups/functions.

Risks and maintenance hotspots:
- The file is highly table-driven and manually repetitive; correctness depends on strict alignment between enum IDs, `pinmux_data[]`, group arrays, config-register bitfields, and bias-register maps.
- Alternate mux choices on shared pins are dense, especially VIN/AVB and VIN/DU overlaps plus `PINMUX_IPSR_MSEL` cases like `SEL_VI1_0` / `SEL_VI1_1`; small mistakes would silently reroute peripherals.
- Reserved bits and sparse fields are encoded with `0` placeholders and negative widths in `GROUP(...)`; these are compact but easy to misread during edits.
- No executable logic or local validation is visible here, so regressions would likely surface only at runtime on hardware.

Study notes:
- Read the file in layers: inventory (`enum`, `pinmux_pins`), routing (`pinmux_data`), reusable groups (`*_pins`/`*_mux`), peripheral functions (`*_groups`, `pinmux_functions`), then register encoding (`pinmux_config_regs`, `pinmux_bias_regs`).
- For any peripheral, trace from `function -> group name -> pins/mux marks -> IPSR/GPSR entries -> register definition` to understand the end-to-end mapping.
- VIN and DU sections are the best examples of how this backend models multiple bus widths and pin-sharing variants.
