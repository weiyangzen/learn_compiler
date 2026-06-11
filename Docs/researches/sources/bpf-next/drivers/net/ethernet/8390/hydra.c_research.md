# Research: sources/bpf-next/drivers/net/ethernet/8390/hydra.c

Source group: `group-002379-546e4faf0e47`
Grouped report: `Docs/researches/groups/group-002379-546e4faf0e47_research.md`

## `sources/bpf-next/drivers/net/ethernet/8390/hydra.c`
Purpose: Zorro-II Hydra Amiganet driver using a private instance of the 8390 core.

Important symbols/configuration:
- Zorro integration: `hydra_zorro_tbl`, `hydra_driver`, `hydra_init_one()`, `hydra_remove_one()`.
- Board constants: `HYDRA_NIC_BASE`, `HYDRA_ADDRPROM`, `NESM_START_PG`, `NESM_STOP_PG`.
- Board hooks: `hydra_reset_8390`, `hydra_get_8390_hdr`, `hydra_block_input`, `hydra_block_output`.

Dependencies:
- Amiga/Zorro APIs, direct memory-mapped NIC RAM, private `lib8390.c` inclusion.

Integration role:
- Minimal board glue: claim memory, read MAC from PROM, provide big-endian/word-mode memory accessors, and hand everything else to the 8390 core.

Risks:
- `hydra_reset_8390()` is effectively a stub (“hw reset not there”), so recovery is limited.
- Shared IRQ `IRQ_AMIGA_PORTS` and direct Zorro memory access make correctness platform-specific.
- Buffer I/O assumes fixed onboard RAM geometry and manual wrap logic.

Study notes:
- Compared with other board drivers, this one is intentionally thin; most logic is in simple memory-copy helpers and registration.
