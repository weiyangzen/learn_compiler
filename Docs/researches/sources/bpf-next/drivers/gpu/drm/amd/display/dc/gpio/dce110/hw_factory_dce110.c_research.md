# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dce110/hw_factory_dce110.c

Source group: `group-001420-d27adef62e20`
Grouped report: `Docs/researches/groups/group-001420-d27adef62e20_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dce110/hw_factory_dce110.c`
Purpose: DCE11.0 GPIO hardware-factory implementation that maps logical GPIO/HPD/DDC pins to generation-specific register tables and init callbacks. Key symbols: static register arrays `hpd_regs`, `ddc_data_regs`, `ddc_clk_regs`; `define_ddc_registers`, `define_hpd_registers`; `funcs`; and `dal_hw_factory_dce110_init`. Dependencies/integration: consumes generic GPIO/DDC/HPD abstractions plus generated DCE11 register headers and shared `hpd_regs.h`/`ddc_regs.h`; used to populate a `struct hw_factory` for this ASIC family. Risks/study notes: pin counts are hardcoded; DDC/HPD indexing assumes `pin->id` and `en` are valid, with only `ASSERT_CRITICAL` guarding unexpected IDs.
