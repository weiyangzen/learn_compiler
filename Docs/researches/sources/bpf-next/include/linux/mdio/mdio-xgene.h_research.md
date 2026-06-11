# Research: sources/bpf-next/include/linux/mdio/mdio-xgene.h

Source group: `group-003772-ef13a84daf67`
Grouped report: `Docs/researches/groups/group-003772-ef13a84daf67_research.md`

## `sources/bpf-next/include/linux/mdio/mdio-xgene.h`
Provides register definitions, bitfield helpers, private state, and function prototypes for the Applied Micro X-Gene MDIO driver. Important symbols include many CSR offsets, field-position macros, `SET_VAL`/`GET_VAL` wrappers, `struct xgene_mdio_pdata`, and read/write helpers for MAC and RGMII MDIO access.
Dependencies are low-level MMIO, spinlocks, clocks (indirectly through `struct clk *`), and the PHY subsystem. Integration role is clearly driver-internal support; risks are register-definition duplication/maintenance, bitfield correctness, and synchronization around `mac_lock` for mixed MAC/MDIO CSR access.
