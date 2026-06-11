# Research: sources/bpf-next/drivers/gpio/gpio-idio-16.c

Source group: `group-001310-5583a275d0b7`
Grouped report: `Docs/researches/groups/group-001310-5583a275d0b7_research.md`

## `sources/bpf-next/drivers/gpio/gpio-idio-16.c`
- Purpose: regmap-backed GPIO library for ACCES IDIO-16 boards, including regmap-IRQ integration.
- Important symbols/configuration: 32 GPIOs split into 16 outputs and 16 inputs; `idio_16_reg_mask_xlate()` maps outputs to even-offset data registers and inputs to odd-offset ones; `idio_16_handle_mask_sync()` enables/disables device IRQ globally based on aggregate mask transitions; `fixed_direction_output` fixes GPIO 0-15 as outputs.
- Dependencies/integration: exported `devm_idio_16_regmap_register()` creates both regmap IRQ chip and gpio-regmap instance; caller provides `regmap_irqs`, `irq`, and flags like `no_status` / `filters`.
- Risks/study notes: IRQ enable is coarse-grained, not per-line hardware masking; optional input filters are globally disabled when `filters` is true; GPIO names are hardcoded user-facing labels.
