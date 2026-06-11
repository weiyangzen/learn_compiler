# Research: sources/bpf-next/drivers/net/ethernet/dec/tulip/Makefile

Source group: `group-002443-e141cd0e861e`
Grouped report: `Docs/researches/groups/group-002443-e141cd0e861e_research.md`

## `sources/bpf-next/drivers/net/ethernet/dec/tulip/Makefile`
- Purpose: object list and build composition for Tulip-family drivers.
- Important symbols/configuration: sets `-DDEBUG` when `CONFIG_NET_TULIP`; standalone module objects for `xircom_cb`, `dmfe`, `winbond-840`, `de2104x`, `tulip`, `uli526x`; composite `tulip-objs` includes `eeprom.o`, `interrupt.o`, `media.o`, `timer.o`, `tulip_core.o`, `21142.o`, `pnic.o`, `pnic2.o`.
- Dependencies/integration: shows `21142.c`, `eeprom.c`, and `interrupt.c` are support units within the single `tulip` driver, while `de2104x.c` and `dmfe.c` are separate drivers in the same family directory.
- Risks: `-DDEBUG` can alter logging/codepaths conditionally compiled in older driver code.
- Study notes: useful map for understanding which source files are linked together versus merely colocated.
