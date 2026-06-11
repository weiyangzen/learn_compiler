# Research: sources/bpf-next/drivers/mfd/atmel-hlcdc.c

Source group: `group-002285-b5147f67f960`
Grouped report: `Docs/researches/groups/group-002285-b5147f67f960_research.md`

## `sources/bpf-next/drivers/mfd/atmel-hlcdc.c`
- Purpose: MFD core for Atmel/Microchip HLCDC/XLCDC blocks, exporting shared regmap/clock/IRQ state to PWM and display-controller children.
- Important symbols: custom regmap backend `regmap_atmel_hlcdc_reg_{read,write}()`, `struct atmel_hlcdc_regmap`, child cells `atmel-hlcdc-pwm` and `atmel-hlcdc-dc`.
- Dependencies/config: MMIO resource, primary IRQ, peripheral/slow clock and either `sys_clk` or `lvds_pll_clk`, platform OF match table.
- Integration role: probe maps registers, acquires clocks/IRQ, builds a custom regmap that waits for clock-domain sync on writes to key controller registers, stores `struct atmel_hlcdc`, then registers PWM and display-controller children.
- Risks: sync wait is only applied for low register offsets `<= ATMEL_HLCDC_DIS`; correctness depends on that boundary matching hardware semantics; no PM hooks in this core.
- Study notes: the custom regmap write path is the main architectural point, hiding HW synchronization constraints from child drivers.
