# Research: sources/bpf-next/drivers/spi/spi-amd.h

Source group: `group-003299-09f5f6559989`
Grouped report: `Docs/researches/groups/group-003299-09f5f6559989_research.md`

## `sources/bpf-next/drivers/spi/spi-amd.h`
- Purpose: shared private header for AMD SPI platform and PCI drivers.
- Important symbols: `enum amd_spi_versions`, `struct amd_spi`, and declaration of `amd_spi_probe_common()`.
- Dependencies: DMA types and generic device/SPI controller types via includers.
- Integration role: the state contract between `spi-amd.c` and `spi-amd-pci.c`.
- Risks: comments say “2025” and the struct is minimal; any future divergence between PCI/platform needs will likely expand this header.
- Study notes: `speed_hz` caches the last programmed speed to avoid redundant register writes.
