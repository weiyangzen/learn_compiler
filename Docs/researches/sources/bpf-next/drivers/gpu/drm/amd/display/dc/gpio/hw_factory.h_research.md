# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/hw_factory.h

Source group: `group-001421-f9a7a742f5e0`
Grouped report: `Docs/researches/groups/group-001421-f9a7a742f5e0_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/hw_factory.h`
Core factory abstraction. `struct hw_factory` carries `number_of_pins[GPIO_ID_COUNT]` plus a vtable of constructors, pin extractors, and register-definition hooks for DDC/HPD/generic objects; every backend in this subset fills this structure, and `gpio_service` relies on these callbacks without much defensive validation.
