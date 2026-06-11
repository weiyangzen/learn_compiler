# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dce120/hw_factory_dce120.c

Source group: `group-001421-f9a7a742f5e0`
Grouped report: `Docs/researches/groups/group-001421-f9a7a742f5e0_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dce120/hw_factory_dce120.c`
Purpose: DCE12 factory backend that builds HPD/DDC register tables and populates `hw_factory_funcs` plus `number_of_pins`. Key configuration is the `REG`/`REGI` address macros over `soc15`/`vega10` base segments, `hpd_regs[]`, `ddc_*_regs[]`, and `define_*_registers()` which attach per-pin register metadata to `hw_hpd`/`hw_ddc`. Integration is via `dal_hw_factory_dce120_init()`; risks are no bounds checks on `en`, `init_generic`/`get_generic_pin` left `NULL` despite `GPIO_ID_GENERIC` count being 7, and duplicated `SF_HPD` macro definitions which are harmless but noisy.
