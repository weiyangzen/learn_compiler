# Research: sources/bpf-next/drivers/pinctrl/renesas/core.h

Source group: `group-003037-35f758ed7a43`
Grouped report: `Docs/researches/groups/group-003037-35f758ed7a43_research.md`

## `sources/bpf-next/drivers/pinctrl/renesas/core.h`
- Purpose: small internal header exposing shared SH PFC APIs between the core, pinctrl, and GPIO pieces.
- Important symbols: `struct sh_pfc_pin_range`, `sh_pfc_register_gpiochip()`, `sh_pfc_register_pinctrl()`, raw/typed register accessors, `sh_pfc_get_pin_index()`, and `sh_pfc_config_mux()`.
- Dependencies: includes `sh_pfc.h` for the main data structures and SoC-table definitions.
- Integration role: the narrow contract between the common runtime and helper modules; most logic lives in `core.c`, while this header keeps only the pieces other files need.
- Risks: minimal by itself, but its API reflects core assumptions such as pin-range translation and shared direct register access.
- Study notes: if tracing call flow, `gpio.c` uses `sh_pfc_get_pin_index()` and raw-reg helpers; pinctrl-side code not shown here will use the same surface.
