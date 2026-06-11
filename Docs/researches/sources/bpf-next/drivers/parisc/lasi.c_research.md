# Research: sources/bpf-next/drivers/parisc/lasi.c

Source group: `group-002942-83378366cc42`
Grouped report: `Docs/researches/groups/group-002942-83378366cc42_research.md`

## `sources/bpf-next/drivers/parisc/lasi.c`
- Purpose: LASI ASIC driver handling ASIC interrupt setup, child IRQ routing, LED initialization, and system power-off integration.
- Important symbols/config: `lasi_choose_irq()` maps child `sversion` values to LASI-local IRQs; `lasi_init_irq()` disables/clears/reset-registers for on-chip devices; `lasi_led_init()` selects machine-specific LED register addresses under `CONFIG_CHASSIS_LCD_LED`; `lasi_power_off()` writes LASI power-control state; `lasi_init_chip()` ties everything together.
- Dependencies: GSC interrupt infrastructure, LED API, sys-off handler registration, PDC register validity checks, parisc device IDs.
- Integration role: another concrete GSC-family ASIC front-end, but broader than ASP because it also owns chassis LEDs and power-off behavior.
- Risks: reset/register offsets are hardcoded per onboard function; LED address selection depends on CPU model tables; probe allocates `struct gsc_asic` dynamically and relies on successful IRQ/request ordering.
- Study notes: compare directly with `asp.c`: same GSC skeleton, plus extra board-control responsibilities.
