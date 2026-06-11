# Research: sources/bpf-next/drivers/pinctrl/actions/pinctrl-owl.h

Source group: `group-002992-6449563e0c7f`
Grouped report: `Docs/researches/groups/group-002992-6449563e0c7f_research.md`

## `sources/bpf-next/drivers/pinctrl/actions/pinctrl-owl.h`
Purpose: shared ABI-like definition layer for OWL pinctrl drivers. It defines the table formats, register-field constants, and helper macros used by SoC-specific source files.

Important symbols/configuration: macros `MUX_PG`, `DRV_PG`, `SR_PG`, `FUNCTION`, `PAD_PULLCTL_CONF`, `PAD_ST_CONF`, `PAD_INFO*`, and `OWL_GPIO_PORT` generate dense static initializers. Core data structures are `struct owl_pingroup`, `struct owl_padinfo`, `struct owl_pinmux_func`, `struct owl_gpio_port`, and `struct owl_pinctrl_soc_data`. It also defines drive-strength enum values and GPIO interrupt encoding constants like `OWL_GPIO_INT_EDGE_RISING`.

Dependencies: depends on register-offset macros being defined by each SoC file before macro expansion. The probe prototype `owl_pinctrl_probe()` is the main entry point consumed by SoC drivers.

Integration role: this header is the schema that binds SoC description files to the generic implementation in `pinctrl-owl.c`. The macros hide repetitive boilerplate and make the SoC files largely data declarations.

Risks: these macros assume consistent naming conventions (`group_name##_pads`, `fname##_groups`, `PAD_PULLCTL##reg`, etc.), so typos silently become compile-time or initialization problems. `struct owl_pingroup` mixes mux, drive, and slew metadata in one type, so unused fields are populated with `-1`; the generic code must respect those sentinels.

Study notes: understanding `owl_pingroup` is critical. A “group” in these drivers may represent a mux selector, a drive-strength selector, or a slew-rate selector depending on which fields are valid.
