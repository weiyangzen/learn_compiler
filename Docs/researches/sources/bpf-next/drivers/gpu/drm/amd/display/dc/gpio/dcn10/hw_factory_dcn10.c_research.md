# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dcn10/hw_factory_dcn10.c

Source group: `group-001421-f9a7a742f5e0`
Grouped report: `Docs/researches/groups/group-001421-f9a7a742f5e0_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dcn10/hw_factory_dcn10.c`
Purpose: first-DCN factory backend, adding generic GPIO mux support on top of HPD/DDC. Important configuration is the `REG`/`REGI` base-address machinery, shared `hpd_regs.h` and `ddc_regs.h`, plus `generic_regs[]`, `generic_shift[]`, and `generic_mask[]` from `generic_regs.h`; `funcs` wires `dal_hw_generic_init/get_pin` and `define_generic_registers()`. Risk/study note: `number_of_pins[GPIO_ID_GENERIC] = 7` but only two `generic_regs` entries exist, so the logical generic-pin space is larger than the mux-register table and callers must not assume every generic enum has a dedicated mux block.
