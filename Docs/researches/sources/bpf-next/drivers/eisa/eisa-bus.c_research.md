# Research: sources/bpf-next/drivers/eisa/eisa-bus.c

Source group: `group-001284-1dfbef13e74a`
Grouped report: `Docs/researches/groups/group-001284-1dfbef13e74a_research.md`

## `sources/bpf-next/drivers/eisa/eisa-bus.c`
- Purpose: core EISA bus implementation: bus registration, slot probing, resource reservation, sysfs attributes, modalias generation, and driver matching.
- Important symbols: `eisa_bus_type`, `eisa_driver_register()/unregister()`, `eisa_root_register()`, `eisa_probe()`, `eisa_init_device()`, and `decode_eisa_sig()`. The generated `eisa_table[]` populates human-readable names when `CONFIG_EISA_NAMES` is set.
- Integration/deps: depends on low-level port I/O (`inb/outb`), EISA root descriptors supplied by `pci_eisa.c` or `virtual_root.c`, sysfs files `signature`, `enabled`, `modalias`, and module parameters `enable_dev[]` / `disable_dev[]` for forced slot state overrides.
- Risks/study notes: slot 0 is special-cased as the mainboard and only gets one tiny resource window. Probe is init-time only and tolerant of missing/disabled cards. `decode_eisa_sig()` uses a static buffer and x86-only VLB priming side effects, so it is intentionally simple/non-reentrant. Resource ownership is manually unwound on failures, so this file is worth reading together with root registration paths.
