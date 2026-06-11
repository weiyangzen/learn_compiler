# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dcn21/hw_factory_dcn21.c

Source group: `group-001421-f9a7a742f5e0`
Grouped report: `Docs/researches/groups/group-001421-f9a7a742f5e0_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dcn21/hw_factory_dcn21.c`
DCN2.1 factory backend for Renoir-class hardware, using `DMU_BASE__INST0_SEG*` addressing and a smaller hardware footprint. Key data are `hpd_regs[]` with five entries, `ddc_*_regs_dcn[]` with five DDC ports, and a single `generic_regs[]` entry; `funcs` still advertises generic/DDC/HPD support. Risks are significant mismatches: `number_of_pins` says DDC data/clock = 8 and generic = 4, but the actual register arrays are much smaller, so correctness depends on higher layers never requesting unsupported enums.
