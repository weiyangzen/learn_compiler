# Research: sources/bpf-next/include/linux/platform_data/x86/spi-intel.h

Source group: `group-003801-0ac0f18c240f`
Grouped report: `Docs/researches/groups/group-003801-0ac0f18c240f_research.md`

## `sources/bpf-next/include/linux/platform_data/x86/spi-intel.h`
Purpose: board-info for Intel PCH/PCU SPI flash controller driver. Key symbols: `enum intel_spi_type` and `struct intel_spi_boardinfo { type, set_writeable, data }`. Integration role is selecting controller variant and optional chipset-specific write-enable flow. Risks/study: `set_writeable` directly manipulates flash write-protection behavior.
