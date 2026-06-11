# Research: sources/bpf-next/drivers/net/ethernet/amd/hplance.c

Source group: `group-002386-a482205d3fbf`
Grouped report: `Docs/researches/groups/group-002386-a482205d3fbf_research.md`

## `sources/bpf-next/drivers/net/ethernet/amd/hplance.c`
Purpose/integration: Thin HP300 DIO wrapper around generic `7990.h` LANCE code; this file mainly probes the board, decodes the MAC from nibble-encoded NVRAM, provides board-specific RAP/RDP accessors with ACK polling, and enables/disables board-level interrupts. Most datapath logic is delegated to the included generic LANCE implementation, which is not visible here.
Risks/study notes: The RAP/RDP helpers spin until `LE_ACK` without any timeout, so a broken board can hang the CPU in register access. Because generic logic is hidden in `7990.h`, the important study angle here is how board-specific glue supplies memory addresses, endianness (`LE_C3_BSWP`), and IRQ gating.
