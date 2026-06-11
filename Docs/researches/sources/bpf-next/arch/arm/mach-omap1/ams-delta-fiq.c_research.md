# Research: sources/bpf-next/arch/arm/mach-omap1/ams-delta-fiq.c

Source group: `group-000700-3c22856cfd09`
Grouped report: `Docs/researches/groups/group-000700-3c22856cfd09_research.md`

## `sources/bpf-next/arch/arm/mach-omap1/ams-delta-fiq.c`
Purpose: C-side setup and deferred IRQ handling for the Amstrad Delta FIQ path. Important symbols: `fiq_buffer[1024]`, `deferred_fiq()`, `ams_delta_init_fiq()`, global `irq_chip`, `irq_data[]`, `irq_counter[]`, and `fiq_handler fh`. Dependencies: GPIO chip ownership APIs, ARM FIQ APIs, interrupt controller MMIO, `qwerty_fiqin_start/end`, and the serio platform device passed in. Integration role: claims FIQ, installs the assembly handler, sets up the shared buffer/registers, redirects GPIO-bank IRQs to FIQ, and uses a normal IRQ to replay non-keyboard events safely. Risks/study notes: depends on the default OMAP GPIO IRQ handler semantics and on exact register programming of interrupt routing; resource cleanup is partial and the shared buffer is a custom ABI.
