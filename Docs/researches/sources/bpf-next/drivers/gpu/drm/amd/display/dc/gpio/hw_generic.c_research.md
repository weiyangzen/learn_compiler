# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/hw_generic.c

Source group: `group-001421-f9a7a742f5e0`
Grouped report: `Docs/researches/groups/group-001421-f9a7a742f5e0_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/hw_generic.c`
Purpose: hardware generic GPIO mux implementation. `set_config()` is the main logic, programming `GENERIC_EN` and `GENERIC_SEL` in the mux register described by `generic_regs.h`; `dal_hw_generic_init()` and `dal_hw_generic_get_pin()` provide object creation/extraction. Risk/study point: the constructor validates `en` against `GPIO_DDC_LINE_MAX`, which looks like copy/paste from DDC code rather than a generic-specific limit, so enum-range safety depends on external discipline.
