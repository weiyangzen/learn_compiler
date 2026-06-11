# Research: sources/bpf-next/drivers/char/hw_random/Kconfig

Source group: `group-001083-cffe1378da0e`
Grouped report: `Docs/researches/groups/group-001083-cffe1378da0e_research.md`

## `sources/bpf-next/drivers/char/hw_random/Kconfig`
- Purpose: Kconfig menu defining the hwrng core and a large matrix of architecture/platform-specific RNG drivers.
- Important symbols/configuration: `HW_RANDOM` core tristate defaults to `m`; each `HW_RANDOM_*` option binds a driver module name, dependencies (`HAS_IOMEM`, `PCI`, `OF`, arch guards, firmware interfaces), and defaults.
- Dependencies: Kconfig symbols across many subsystems; `UML_RANDOM` selects `HW_RANDOM`.
- Integration role: Build-time feature gate and platform routing for `rng-core` plus individual providers.
- Risks: Defaults vary by platform and can silently enable many drivers under `COMPILE_TEST`; some entries depend redundantly on `HW_RANDOM` even inside the menu.
- Study notes: Useful map from config symbol to module filename, especially for matching with the Makefile.
