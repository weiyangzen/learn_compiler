# Research: sources/bpf-next/drivers/pinctrl/pinctrl-upboard.c

Source group: `group-003024-102d1a96f76c`
Grouped report: `Docs/researches/groups/group-003024-102d1a96f76c_research.md`

## `sources/bpf-next/drivers/pinctrl/pinctrl-upboard.c`
- Purpose: pinctrl/pinmux + GPIO-forwarder driver for UP board FPGA-backed header pins, with per-board data for UP and UP2 variants and DMI-based default mappings.
- Important symbols: `struct upboard_pinctrl`, `struct upboard_pinctrl_data`, `struct upboard_pingroup`; `upboard_pinctrl_set_mux()` applies either FPGA “function” mode or GPIO enable+direction per pin; `upboard_pinctrl_probe()` selects pin tables from `fpga->fpga_data->type`, allocates `regmap_field`s for function/enable/direction bits, registers pinctrl, mappings, and a sparse forwarded gpiochip.
- Configuration/data model: large static pin/group/function tables encode header pin numbering, muxable pins, per-group pin modes, and default device mappings like `pinctrl_map_apl01`. `UPBOARD_PINGROUP()` supports either one mode for all pins or a per-pin mode array.
- Dependencies: Linux pinctrl core/generic helpers, regmap fields, UP board FPGA MFD definitions (`upboard-fpga.h`), GPIO forwarder framework, DMI matching. Uses `devm_pinctrl_register_and_init()`, `pinmux_generic_add_function()`, `pinctrl_generic_add_group()`.
- Integration role: bridges logical Linux pinctrl/GPIO consumers to FPGA-controlled mux bits and external GPIO descriptors (`gpiod_get_index(dev, "external", pin, 0)`), exposing only header pins through a sparse range.
- Risks: default DMI map references `"ssp0_grp"` / `"ssp0"` but this file only defines `"spi2_grp"` / `"spi2"` for UP data, which looks inconsistent and may break default pin selection unless another layer aliases it. Error handling is generally solid, but mux semantics depend on `drv_data`-supplied `reg_field`s being correct for specific pins.
- Study notes: good example of a mixed-function pinctrl where “function mode” is not universal per pin; some groups force GPIO direction instead of a dedicated hardware mux state.
