# Research: sources/bpf-next/arch/mips/include/asm/mach-loongson64/boot_param.h

Source group: `group-000774-3d843a233b4d`
Grouped report: `Docs/researches/groups/group-000774-3d843a233b4d_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-loongson64/boot_param.h`
Purpose: firmware/boot-parameter ABI for Loongson64 systems. It defines memory-type IDs, firmware structs for memory map, CPU info, UARTs, sensors, IRQ routing, board devices, special attributes, SMBIOS, reset hooks, and global externs like `loongson_memmap`; integration role is parsing firmware-provided platform description into kernel setup. Risks/study: these packed structs are effectively a stable firmware ABI, so field ordering and sizes are critical.
