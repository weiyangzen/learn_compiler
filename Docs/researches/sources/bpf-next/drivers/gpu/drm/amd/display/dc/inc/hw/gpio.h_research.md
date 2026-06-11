# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/hw/gpio.h

Source group: `group-001431-3c223e11ae97`
Grouped report: `Docs/researches/groups/group-001431-3c223e11ae97_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/hw/gpio.h`
- Basic GPIO object definition for DAL/DC hardware pins.
- `struct gpio` stores owning service, concrete `hw_gpio_pin`, logical id, enable index, mode, optional VBIOS-defined output state, and a tagged union of DDC/generic/HPD hardware wrappers. The commented-out `gpio_funcs` block suggests older or deferred factory/translation APIs.
- Integration/risk notes: this is a data-model header rather than an active interface header. Risks are mode/container mismatches and reliance on external allocation/dispatch discipline since the type itself does not enforce which union arm is valid.
