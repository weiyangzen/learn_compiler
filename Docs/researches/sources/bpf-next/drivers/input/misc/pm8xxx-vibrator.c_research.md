# Research: sources/bpf-next/drivers/input/misc/pm8xxx-vibrator.c

Source group: `group-002023-ad2c623c066b`
Grouped report: `Docs/researches/groups/group-002023-ad2c623c066b_research.md`

## `sources/bpf-next/drivers/input/misc/pm8xxx-vibrator.c`
- Purpose: FF memless vibrator driver for several Qualcomm PMICs (PM8058/PM8921/PM8916/PMI632), mapping rumble magnitude to PMIC drive voltage configuration.
- Important symbols/config: Per-variant register layout in `struct pm8xxx_regs`, dynamic level macros `VIB_*`, runtime state `struct pm8xxx_vib`, and worker `pm8xxx_work_handler()` that converts FF speed to an mV-equivalent level and programs the PMIC.
- Dependencies: Parent regmap, OF match data for register layout, input FF memless API, workqueues, PM sleep ops.
- Integration role: `probe()` reads the base register offset from the child `reg` property, combines it with variant-specific offsets, switches the vibrator into manual mode, creates the FF input device, and registers it. Effects only update `speed`; the worker computes the real level and writes enable/drive registers.
- Risks: Voltage scaling differs across PMIC families and is encoded through macros that depend on whether a second drive register exists. Suspend force-disables hardware without updating `active`, so post-resume state restoration is not attempted. Manual-mode preparation assumes preserving only certain bits in the drive register.
- Study notes: The driver’s essence is “FF strength byte -> scaled millivolt drive -> bitfield writes.” Variant abstraction is clean and worth reusing as a pattern for closely related PMIC blocks.
