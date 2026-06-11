# Research: sources/bpf-next/include/linux/mdio-bitbang.h

Source group: `group-003772-ef13a84daf67`
Grouped report: `Docs/researches/groups/group-003772-ef13a84daf67_research.md`

## `sources/bpf-next/include/linux/mdio-bitbang.h`
Provides the abstraction for software-bitbanged MDIO buses. `struct mdiobb_ops` defines four line-control callbacks, `struct mdiobb_ctrl` stores ops and optional Clause 22 opcode overrides, and the API exposes C22/C45 read/write helpers plus allocation/free of an unregistered `mii_bus`.
Dependency is the PHY subsystem. Integration role is adapter glue for GPIO-like MDIO implementations; biggest risks are timing/electrical correctness living outside this header and controller-specific opcode overrides that can subtly break standard transactions.
