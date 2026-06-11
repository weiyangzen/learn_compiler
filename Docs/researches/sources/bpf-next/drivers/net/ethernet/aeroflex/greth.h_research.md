# Research: sources/bpf-next/drivers/net/ethernet/aeroflex/greth.h

Source group: `group-002381-fa7a03f14b22`
Grouped report: `Docs/researches/groups/group-002381-fa7a03f14b22_research.md`

## `sources/bpf-next/drivers/net/ethernet/aeroflex/greth.h`
- Purpose: shared hardware ABI/header for `greth.c`.
- Important symbols/config: defines register bit masks for control/status/MDIO, TX/RX descriptor status bits, ring sizes (`GRETH_{TX,RX}BD_NUM` = 128), buffer sizing (`MAX_FRAME_SIZE` = 1520), and the on-device register layout `struct greth_regs`.
- Data structures: `struct greth_bd` is the DMA descriptor ABI (`stat`, `addr`), and `struct greth_private` stores per-device rings, buffer pointers, DMA addresses, PHY/link state, feature flags, and NAPI/locking objects.
- Dependencies/integration: depends on `linux/phy.h`; everything here is consumed directly by `greth.c`.
- Risks/study notes: this header is effectively the contract between software and the GRETH hardware. Descriptor bit meanings and fixed ring sizes are central to both RX/TX implementations, so this file is the best starting point when correlating driver logic to hardware behavior.
