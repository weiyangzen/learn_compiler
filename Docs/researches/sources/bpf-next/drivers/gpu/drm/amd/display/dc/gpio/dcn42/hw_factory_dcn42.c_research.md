# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dcn42/hw_factory_dcn42.c

Source group: `group-001421-f9a7a742f5e0`
Grouped report: `Docs/researches/groups/group-001421-f9a7a742f5e0_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dcn42/hw_factory_dcn42.c`
Purpose: DCN4.2 factory for hardware where legacy `DC_GPIO_HPD_*` GPIO registers are gone. Key changes are the local override of `HPD_REG_LIST` to expose only `DC_HPD_INT_STATUS` and `DC_HPD_TOGGLE_FILT_CNTL`, and generic support reduced to zeroed placeholder tables (`SF_GENERIC` writes `0`, all `generic_*` structs are zero-initialized). Integration is still through standard factory callbacks, but risks are high: generic pin counts remain nonzero despite stubbed register tables, and HPD/generic semantics have diverged sharply from older backends.
