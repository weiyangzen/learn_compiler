# Research: sources/bpf-next/arch/microblaze/include/asm/io.h

Source group: `group-000764-b290c94ae7f3`
Grouped report: `Docs/researches/groups/group-000764-b290c94ae7f3_research.md`

## `sources/bpf-next/arch/microblaze/include/asm/io.h`
Purpose: IO mapping and endian-aware MMIO access API. Important pieces are `_IO_BASE/_ISA_MEM_BASE`, `ioremap/iounmap` declarations, `out_be*/in_be*`, `out_le*/in_le*`, and byte ops `out_8/in_8`; PCI-specific bases exist only under `CONFIG_PCI`. Integration role is foundational for device drivers and platform code.
