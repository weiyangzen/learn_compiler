# Research: sources/bpf-next/drivers/ssb/host_soc.c

Source group: `group-003314-9224f5aa4ccb`
Grouped report: `Docs/researches/groups/group-003314-9224f5aa4ccb_research.md`

## `sources/bpf-next/drivers/ssb/host_soc.c`
- Purpose: bus operations for directly memory-mapped SSB-on-SoC deployments and retrieval of board/SPROM invariants from BCM47xx NVRAM.
- Important symbols: `ssb_host_soc_ops`, optional block I/O helpers, and `ssb_host_soc_get_invariants`.
- Dependencies/integration: used by `ssb_bus_host_soc_register` in `main.c`; direct MMIO offsets are computed as `core_index * SSB_CORE_SIZE + register offset`. NVRAM provides board vendor/type and CardBus-slot hints, while SPROM content is filled via fallback.
- Configuration role: host ops are only used with `CONFIG_SSB_HOST_SOC`; block read/write depends on `CONFIG_SSB_BLOCKIO`.
- Risks: invariant parsing is best-effort and tolerates malformed NVRAM strings by warning and falling back. MMIO access has no transport indirection beyond direct read/write helpers, so wrong base address is catastrophic.
- Study notes: this is the cleanest view of the generic `ssb_bus_ops` contract because it lacks PCI core switching complexity.
