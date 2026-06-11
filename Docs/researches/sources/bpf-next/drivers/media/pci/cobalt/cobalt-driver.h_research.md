# Research: sources/bpf-next/drivers/media/pci/cobalt/cobalt-driver.h

Source group: `group-002157-1635e6eb0bde`
Grouped report: `Docs/researches/groups/group-002157-1635e6eb0bde_research.md`

## `sources/bpf-next/drivers/media/pci/cobalt/cobalt-driver.h`
- Purpose: master internal header for constants, memory map macros, structures, and BAR/bus helpers.
- Important symbols: stream counts and node IDs, system status/control bit definitions, BAR1 block bases, `struct cobalt_stream`, `struct cobalt`, inline MMIO helpers, and bus access helpers (`cobalt_bus_read32`, `cobalt_bus_write16/32`).
- Dependencies: V4L2/VB2 core, PCI/I2C/workqueue primitives, generated FPGA memmap headers.
- Integration role: shared ABI between all Cobalt source files and the generated register-package headers.
- Risks: many macros encode hardware layout directly; `cobalt_bus_write32()` takes `u16 data`, which looks mismatched for a 32-bit write helper; stream array is sized to `DMA_CHANNELS_MAX` while higher-level code assumes specific indices.
- Study notes: this header is the key map for BAR0 DMA registers vs BAR1 FPGA/CPLD/flash registers.
