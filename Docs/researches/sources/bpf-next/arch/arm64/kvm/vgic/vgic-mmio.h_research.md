# Research: sources/bpf-next/arch/arm64/kvm/vgic/vgic-mmio.h

Source group: `group-000741-fa6d236d66b7`
Grouped report: `Docs/researches/groups/group-000741-fa6d236d66b7_research.md`

## `sources/bpf-next/arch/arm64/kvm/vgic/vgic-mmio.h`

- Purpose: shared interface/header for VGIC MMIO emulation. It defines register-region descriptors, access flags, IRQ-address mapping macros, and exported helper prototypes.
- Important symbols/config:
  - `struct vgic_register_region` supports both normal VGIC and ITS register callbacks, plus optional userspace-specific read/write handlers.
  - `VGIC_ACCESS_{8bit,32bit,64bit}` encode allowed access widths.
  - `VGIC_ADDR_TO_INTID(addr, bits)` and related macros convert register offsets into interrupt IDs for per-IRQ register blocks.
  - Descriptor-construction macros (`REGISTER_DESC_WITH_*`) are heavily used by v2/v3/ITS register tables.
- Dependencies/integration:
  - Shared by all MMIO implementation files and indirectly by device-API code.
  - Exposes helper APIs such as `extract_bytes()`, `update_64bit_reg()`, `vgic_uaccess()`, and sanitizers for BASER/cacheability fields.
- Risks:
  - The unioned function pointers require callers to respect `iodev_type`; misuse would be type-unsafe.
  - Address-to-INTID macros assume power-of-two bits-per-IRQ layouts.
- Study notes:
  - Small file, but it defines the table-driven pattern used throughout the VGIC subsystem.
  - Understanding `struct vgic_register_region` makes the MMIO source files much easier to read.
