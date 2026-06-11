# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/hw_gpio.h

Source group: `group-001422-d29ae37ef05f`
Grouped report: `Docs/researches/groups/group-001422-d29ae37ef05f_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/hw_gpio.h`
- Purpose: declares the base GPIO abstraction, per-pin vtable, register-description structs, and the concrete `struct hw_gpio`.
- Important symbols: `struct hw_gpio_pin_funcs` defines the public GPIO operations; `FROM_HW_GPIO_PIN`/`HW_GPIO_FROM_BASE` are the key downcast helpers; `struct hw_gpio` stores saved register state plus a `const struct gpio_registers *regs`.
- Dependencies: includes `gpio_regs.h` for register metadata and uses `enum gpio_id`, `enum gpio_mode`, `enum gpio_result`, and `struct dc_context` from surrounding GPIO/DC headers.
- Integration role: derived implementations fill `regs`, assign function tables, and reuse the common helpers declared here.
- Risks/study notes: header comments mention mux support and derived-class constructors, but `struct hw_gpio_mux_reg` is only declared, not used in this subset.
