# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/gpio_regs.h

Source group: `group-001421-f9a7a742f5e0`
Grouped report: `Docs/researches/groups/group-001421-f9a7a742f5e0_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/gpio_regs.h`
Base register-description type shared by HPD/DDC/generic backends. `struct gpio_registers` stores register address, mask, and shift triplets for `MASK`, `A`, `EN`, and `Y`, which all backend-specific register structs embed as their first member.
