# Research: sources/bpf-next/drivers/char/hw_random/mpfs-rng.c

Source group: `group-001083-cffe1378da0e`
Grouped report: `Docs/researches/groups/group-001083-cffe1378da0e_research.md`

## `sources/bpf-next/drivers/char/hw_random/mpfs-rng.c`
- Purpose: PolarFire SoC RNG driver implemented through the Microchip system controller mailbox, not direct MMIO RNG registers.
- Important symbols: mailbox command constants (`CMD_OPCODE 0x21`), `mpfs_rng_read()` looping `mpfs_blocking_transaction()` and copying up to 32-byte responses.
- Dependencies: `mpfs_sys_controller_get()`, MPFS mailbox/message/response structures from `soc/microchip/mpfs.h`, platform driver infrastructure, hwrng core.
- Integration role: Treats the system controller as the entropy provider and surfaces it as a normal hwrng device.
- Risks: Read path does repeated blocking mailbox transactions; `wait==false` only limits loop count after one transaction, not transaction blocking behavior itself.
- Study notes: Hardware response granularity is 32 bytes, larger than many other drivers’ 4-byte words.
