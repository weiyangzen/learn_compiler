# Research: sources/bpf-next/drivers/net/ethernet/sunplus/spl2sw_register.h

Source group: `group-002663-b67ef3af96f5`
Grouped report: `Docs/researches/groups/group-002663-b67ef3af96f5_research.md`

## `sources/bpf-next/drivers/net/ethernet/sunplus/spl2sw_register.h`
Register map for the Sunplus switch/MAC block, covering interrupt status/mask, descriptor base pointers, PHY access, VLAN, CPU/port control, and queue trigger registers. This file is the hardware ABI for all Sunplus `.c` files; study it alongside `spl2sw_define.h` to understand which fields are software-owned versus hardware-owned.
