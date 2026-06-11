# Research: sources/bpf-next/drivers/mfd/arizona.h

Source group: `group-002285-b5147f67f960`
Grouped report: `Docs/researches/groups/group-002285-b5147f67f960_research.md`

## `sources/bpf-next/drivers/mfd/arizona.h`
- Purpose: internal header tying Arizona transport/core/IRQ files together.
- Important symbols: extern declarations for per-bus regmap configs, regmap-irq chips, `arizona_pm_ops`, and exported lifecycle helpers `arizona_dev_init/exit()` and IRQ init/exit.
- Dependencies/config: includes `linux/mfd/arizona/core.h` transitively through users; relies on `struct arizona` definition from external headers.
- Integration role: defines the internal ABI across Arizona MFD compilation units.
- Risks: no local type definitions beyond externs, so mismatches between declarations and implementations would surface only at build/link time.
- Study notes: useful as an index of which chip families currently have dedicated regmap/IRQ descriptors.
