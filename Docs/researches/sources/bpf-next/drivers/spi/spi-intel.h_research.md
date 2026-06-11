# Research: sources/bpf-next/drivers/spi/spi-intel.h

Source group: `group-003304-40be8ad5162d`
Grouped report: `Docs/researches/groups/group-003304-40be8ad5162d_research.md`

## `sources/bpf-next/drivers/spi/spi-intel.h`
- Purpose: small public header for the Intel SPI core.
- Important symbols/config: exports `intel_spi_groups[]` for sysfs attribute sharing and `intel_spi_probe()` for transport wrappers; includes `linux/platform_data/x86/spi-intel.h` for `intel_spi_boardinfo`.
- Dependencies/integration: used by both PCI and platform frontends to invoke the shared probe path.
- Risks: none beyond tight coupling to the x86 platform-data contract.
- Study notes: confirms the intended split: transport-specific probe code is outside, controller logic stays in `spi-intel.c`.
