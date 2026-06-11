# Research: sources/bpf-next/drivers/net/ethernet/atheros/atl1c/atl1c.h

Source group: `group-002396-08b0e7c92da5`
Grouped report: `Docs/researches/groups/group-002396-08b0e7c92da5_research.md`

## `sources/bpf-next/drivers/net/ethernet/atheros/atl1c/atl1c.h`
Purpose: main shared driver header for `atl1c`, defining descriptor layouts, software ring/buffer structures, adapter/hardware state, wake/VLAN helpers, and MMIO access macros.
Important symbols/configuration: TPD/RRS bit layouts, `struct atl1c_hw`, ring structs, `struct atl1c_adapter`, queue limits, buffer flag state machine, and register access wrappers like `AT_READ_REG`. Dependencies are Linux net/pci/skbuff/NAPI APIs plus `atl1c_hw.h`; study notes: this header is the contract between `main`, `hw`, and `ethtool`, and the hibernate-aware read macros intentionally double-read registers, which is subtle hardware-facing behavior.
