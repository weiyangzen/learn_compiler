# Research: sources/bpf-next/drivers/spi/spi-intel-platform.c

Source group: `group-003304-40be8ad5162d`
Grouped report: `Docs/researches/groups/group-003304-40be8ad5162d_research.md`

## `sources/bpf-next/drivers/spi/spi-intel-platform.c`
- Purpose: platform-device wrapper for the same Intel SPI flash core.
- Important symbols/config: `intel_spi_platform_probe()` expects `struct intel_spi_boardinfo` in platform data and ioremaps resource 0 before calling `intel_spi_probe()`.
- Dependencies/integration: platform driver shares the `intel_spi_groups` sysfs attributes from the core and exposes alias `platform:intel-spi`.
- Risks: no fallback if platform data is absent; all family-specific behavior must be pre-populated by the parent platform code.
- Study notes: essentially transport glue; useful only in combination with `spi-intel.c` and platform data definitions from the x86 header.
