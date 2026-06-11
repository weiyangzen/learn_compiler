# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_rom.c

Source group: `group-001666-11c7e6d62aa6`
Grouped report: `Docs/researches/groups/group-001666-11c7e6d62aa6_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_rom.c`
- Purpose: provides a small abstraction for reading Intel display ROM data either from mapped PCI option ROM or from SPI via MMIO-triggered uncore reads.
- Important symbols/config: internal `struct intel_rom` holds backend-specific state and function pointers; constructors are `intel_rom_spi()` and `intel_rom_pci()`; shared accessors are `intel_rom_read32/16()`, `intel_rom_read_block()`, `intel_rom_find()`, `intel_rom_size()`, and `intel_rom_free()`.
- Dependencies and integration: SPI mode uses `intel_uncore` plus `intel_oprom_regs.h`; PCI mode uses `pci_map_rom()` / `pci_unmap_rom()`; this is a reusable binary-access layer for option-ROM parsing code elsewhere.
- Risks and study notes: the generic `intel_rom_read_block()` fallback copies in 32-bit increments and assumes size compatibility with that path; SPI mode hardcodes `rom->size = 0x200000` in this file; only the PCI backend installs a custom `free` or block reader.
