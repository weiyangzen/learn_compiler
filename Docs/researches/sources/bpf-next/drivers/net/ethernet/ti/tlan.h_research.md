# Research: sources/bpf-next/drivers/net/ethernet/ti/tlan.h

Source group: `group-002670-2f57ea5d4b16`
Grouped report: `Docs/researches/groups/group-002670-2f57ea5d4b16_research.md`

## `sources/bpf-next/drivers/net/ethernet/ti/tlan.h`
- Purpose: shared ThunderLAN ABI/header defining register offsets, descriptor formats, private driver state, timer IDs, EEPROM/MII constants, and small inline I/O/hash helpers.
- Important symbols: `struct tlan_buffer`, `struct tlan_list`, `struct tlan_priv`; host/DIO register definitions; interrupt codes and descriptor status bits; PHY register bitfields; inline DIO accessors and `tlan_hash_func()`.
- Dependencies/config: includes `linux/io.h`, `linux/types.h`, and `linux/netdevice.h`; meant to be consumed directly by `tlan.c` and tightly mirrors the hardware programming model.
- Integration role: provides the binary-contract layer for the ThunderLAN driver: descriptor layout, MMIO/I/O-port register numbers, and the meaning of status/control bits used throughout `tlan.c`.
- Risks: nearly everything is hardcoded to I/O-port access and legacy register semantics; the private struct embeds board-specific assumptions and timer state; helper macros like `CIRC_INC` and raw bit I/O wrappers are terse and easy to misuse.
- Study notes: separate “host registers” from “internal DIO registers” first, then map how the ring descriptor bits (`TLAN_CSTAT_*`) and PHY/MII constants feed the code paths in `tlan.c`.
