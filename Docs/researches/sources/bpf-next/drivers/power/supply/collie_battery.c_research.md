# Research: sources/bpf-next/drivers/power/supply/collie_battery.c

Source group: `group-003104-a096db48d8bb`
Grouped report: `Docs/researches/groups/group-003104-a096db48d8bb_research.md`

## `sources/bpf-next/drivers/power/supply/collie_battery.c`
- Purpose: board-specific battery/charging driver for Sharp Collie devices using UCB1x00 ADC channels and GPIO-controlled charging.
- Important symbols/config: `struct collie_bat` models per-pack state and ADC wiring; global `collie_bat_main` and `collie_bat_bu` instances represent main and backup batteries; `collie_read_bat()` and `collie_read_temp()` power measurement rails, sample the UCB ADC, and convert to engineering units.
- Dependencies/integration: `ucb1x00` MFD/ADC, machine-specific GPIO names, power-supply core, machine check `machine_is_collie()`, and an IRQ on the “main battery full” GPIO.
- Integration role: probe acquires board GPIOs, registers two battery supplies, schedules work on GPIO and external-power changes, and updates charger enable/full/discharging state in `collie_bat_update()`.
- Risks/study notes: driver state is singleton/global and tightly bound to one machine; each measurement path sleeps and toggles hardware rails, so reads are comparatively expensive; absent batteries return `-ENODEV` for most properties; charger/full logic is heuristic and based on external supply plus one full GPIO rather than a dedicated fuel gauge.
