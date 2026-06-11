# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dcn401/hw_factory_dcn401.c

Source group: `group-001421-f9a7a742f5e0`
Grouped report: `Docs/researches/groups/group-001421-f9a7a742f5e0_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dcn401/hw_factory_dcn401.c`
Purpose: DCN4.01 factory backend with four real DDC ports, two dummy DDC slots, VGA fallback, and nominal generic support. Important symbols are the trimmed `hpd_regs[]` table, DDC arrays with explicit dummy entries, and shared generic mux machinery. The biggest visible risk is inconsistency: `number_of_pins[GPIO_ID_HPD] = 5` but `hpd_regs[]` only has four entries because `hpd_regs(4)` is commented out, so `define_hpd_registers()` can index out of bounds if HPD5 is requested.
