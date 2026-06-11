# Research: sources/bpf-next/arch/m68k/coldfire/nettel.c

Source group: `group-000754-099e53657a8a`
Grouped report: `Docs/researches/groups/group-000754-099e53657a8a_research.md`

## `sources/bpf-next/arch/m68k/coldfire/nettel.c`
NETtel board code for two SMC91x NICs. It remaps one NIC’s address decode, sets chip-select timing, enables autovectoring, writes MAC addresses from flash (or a default), and registers two `smc91x` platform devices; key helpers are `nettel_smc91x_init()` and `nettel_smc91x_setmac()`. Integration is highly board-specific bring-up layered on legacy ColdFire IRQ/GPIO APIs; risks are magic flash/MMIO constants and low-level remap sequencing.
