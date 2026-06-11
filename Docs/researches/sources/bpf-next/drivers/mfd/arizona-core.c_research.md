# Research: sources/bpf-next/drivers/mfd/arizona-core.c

Source group: `group-002285-b5147f67f960`
Grouped report: `Docs/researches/groups/group-002285-b5147f67f960_research.md`

## `sources/bpf-next/drivers/mfd/arizona-core.c`
- Purpose: large shared core for Wolfson/Cirrus Arizona codecs/PMIC-style devices, covering power sequencing, reset, runtime PM, patches, clocks, IRQ setup, and child MFD registration.
- Important symbols: `arizona_clk32k_enable/disable()`, boot/poll helpers, freerun SYSCLK patch helpers, runtime/system PM ops `arizona_pm_ops`, subdevice arrays per chip family, top-level `arizona_dev_init()` and `arizona_dev_exit()`.
- Dependencies/config: regmap, regulators, optional reset GPIO, runtime PM, external patch/IRQ/regmap configs declared elsewhere, DT parsing of old Wolfson bindings, multiple chip IDs/revisions.
- Integration role: bus-specific frontends populate `struct arizona` then call `arizona_dev_init()`, which powers the chip, validates ID, applies patches, configures clocks/micbias/GPIO defaults, initializes IRQs, and registers family-specific children like codec/gpio/haptics/pwm/ldo1/micsupp.
- Risks: complex multi-path power sequencing with many partial-failure unwinds; behavior depends strongly on `arizona->type`, revision, and whether DCVDD is external; several setup writes ignore return values late in init (for GPIO defaults/micbias).
- Study notes: this file is the center of the Arizona stack; understanding it requires tracking the lifetime of `regcache_cache_only`, `has_fully_powered_off`, and patch application across suspend/resume.
