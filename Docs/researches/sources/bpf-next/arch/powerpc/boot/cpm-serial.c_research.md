# Research: sources/bpf-next/arch/powerpc/boot/cpm-serial.c

Source group: `group-000808-0e8bc6874e65`
Grouped report: `Docs/researches/groups/group-000808-0e8bc6874e65_research.md`

## `sources/bpf-next/arch/powerpc/boot/cpm-serial.c`
Boot-wrapper serial console backend for Freescale CPM SMC/SCC UARTs. It models CPM registers/BDs, issues CPM1/CPM2 commands, initializes buffer descriptors in MURAM, rehomes parameter RAM for CPM2 SMC when needed, and exposes `open/putc/getc/tstc` callbacks through `serial_console_data`.

Dependencies are boot-wrapper I/O primitives, FDT helpers (`dt_get_virtual_reg`, `finddevice`, `get_parent`), and CPM register layout/device-tree conventions. Integration role: early console transport for boards whose firmware already configured CPM serial hardware. Risks/study points: it assumes a compatible DT layout and available MURAM chunking; descriptor placement and direct register pokes are highly hardware-specific.
