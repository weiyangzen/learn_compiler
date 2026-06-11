# Research: sources/bpf-next/arch/mips/include/asm/mips-boards/piix4.h

Source group: `group-000775-5f25c565feac`
Grouped report: `Docs/researches/groups/group-000775-5f25c565feac_research.md`

## `sources/bpf-next/arch/mips/include/asm/mips-boards/piix4.h`
Purpose: Intel PIIX4 southbridge config-space and PM register constants for MIPS boards. Important configuration covers PIRQ routing, SERIRQ, top-of-memory, IDE decode enable bits, PM base/misc bits, PM I/O suspend control, and the `PIIX4_SUSPEND_MAGIC` value; it has no complex dependencies. Integration is southbridge setup and power-management control from board code; risk is straightforward register-ABI fragility if the wrong PCI function or offset is used.
