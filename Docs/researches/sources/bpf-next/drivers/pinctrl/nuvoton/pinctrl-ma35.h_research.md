# Research: sources/bpf-next/drivers/pinctrl/nuvoton/pinctrl-ma35.h

Source group: `group-003014-f748f94f3aab`
Grouped report: `Docs/researches/groups/group-003014-f748f94f3aab_research.md`

## `sources/bpf-next/drivers/pinctrl/nuvoton/pinctrl-ma35.h`
- Shared header for MA35-family pinctrl drivers. It defines the SoC description contract consumed by `pinctrl-ma35.c` and the macros used by SoC frontend files to declare pin tables.
- Important types are `struct ma35_mux_desc`, `struct ma35_pin_data`, and `struct ma35_pinctrl_soc_info`. The critical callback is `get_pin_num(offset, shift)`, which lets the common DT parser convert mux-register coordinates into global pin numbers.
- `MA35_PIN()` is the main declaration macro. It builds a `pinctrl_pin_desc` with a `drv_data` payload containing the mux register offset/shift and an inline mux-name table created from `MA35_MUX()` entries.
- Integration role: SoC files like `pinctrl-ma35d1.c` use these macros to emit the static pin catalog, then hand a filled `ma35_pinctrl_soc_info` to `ma35_pinctrl_probe()`.
- Study note: in the visible common driver, the per-pin `muxes` metadata stored in `drv_data` is not consulted during DT parsing or mux programming. That means the pin table is partly declarative documentation, and DT `nuvoton,pins` values are not validated against the named mux list.
- Risk: because mux names/mux values exist both in the SoC pin table and in DT, drift can occur silently unless another validation path exists outside the shown code.
