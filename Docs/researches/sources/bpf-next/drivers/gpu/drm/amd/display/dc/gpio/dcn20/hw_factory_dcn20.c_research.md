# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dcn20/hw_factory_dcn20.c

Source group: `group-001421-f9a7a742f5e0`
Grouped report: `Docs/researches/groups/group-001421-f9a7a742f5e0_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dcn20/hw_factory_dcn20.c`
Purpose: DCN2.0 factory backend with DCN2 DDC/AUX register model (`phy_aux_cntl`, `dc_gpio_aux_ctrl_5`) and generic mux support. Important symbols are the DCN base macros, `ddc_*_regs_dcn[]`, per-port `ddc_shift[]`/`ddc_mask[]`, and `define_*_registers()` assigning port-indexed shift/mask tables. Risks: `number_of_pins` says generic=4 and GSL=0, but generic tables still only have two entries and GSL translate support exists elsewhere; DDC arrays include VGA fallback but no explicit I2CPAD entry.
