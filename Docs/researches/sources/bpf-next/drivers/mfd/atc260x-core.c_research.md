# Research: sources/bpf-next/drivers/mfd/atc260x-core.c

Source group: `group-002285-b5147f67f960`
Grouped report: `Docs/researches/groups/group-002285-b5147f67f960_research.md`

## `sources/bpf-next/drivers/mfd/atc260x-core.c`
- Purpose: shared ATC260x PMIC core for matching variants, customizing regmap locking, setting up IRQ chips, initializing hardware, and registering common child devices.
- Important symbols: custom `regmap_lock_mutex()/unlock`, variant selectors in `atc260x_match_device()`, initialization helpers `atc260x_cmu_reset()` and `atc260x_dev_init()`, exported `atc260x_device_probe()`.
- Dependencies/config: OF match data drives variant selection; per-variant regmap configs, regmap-irq chips, child-cell arrays, and init register descriptions are all defined here.
- Integration role: bus frontends call `atc260x_match_device()` to get a configured regmap template and device metadata, then call `atc260x_device_probe()` after regmap creation to initialize the chip, read revision, install regmap-irq, and add regulator/pwrc/onkey children.
- Risks: custom lock path uses `mutex_trylock()` during late atomic shutdown scenarios, which can fail silently from the caller’s perspective if regmap assumes strict locking; probe hard-requires an IRQ line.
- Study notes: the custom regmap lock is the unusual part; it exists specifically to improve poweroff-time access on slow buses.
