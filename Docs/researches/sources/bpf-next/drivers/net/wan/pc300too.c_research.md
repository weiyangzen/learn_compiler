# Research: sources/bpf-next/drivers/net/wan/pc300too.c

Source group: `group-002718-08ad87ae22e5`
Grouped report: `Docs/researches/groups/group-002718-08ad87ae22e5_research.md`

## `sources/bpf-next/drivers/net/wan/pc300too.c`
- Purpose: PCI driver for Cyclades PC300 synchronous serial cards using the HD64572 SCA-II.
- Important symbols/config: `pc300_set_iface()` configures per-port clocking and RSV media mode via PLX `init_ctrl`; `pc300_pci_init_one()` maps PLX/SCA/RAM BARs, resets the bridge, detects RAM, allocates ports, and initializes SCA support.
- Dependencies: generic HDLC core, PCI APIs, `hd64572.h` plus included `hd64572.c`, PLX9050 register layout.
- Integration role: board-specific PCI/resource logic around a shared SCA transport layer; each port exports an HDLC netdevice with interface ioctls for `V35`, `V24`, or `X21` depending on card type.
- Risks/study notes: card type is inferred partly from EEPROM/PLX state. TE cards are recognized but explicitly “not fully supported.” Like `n2.c`, most packet-ring logic lives in the shared included SCA file.
