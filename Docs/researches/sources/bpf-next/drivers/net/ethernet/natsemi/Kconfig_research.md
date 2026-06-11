# Research: sources/bpf-next/drivers/net/ethernet/natsemi/Kconfig

Source group: `group-002600-cf3392c24524`
Grouped report: `Docs/researches/groups/group-002600-cf3392c24524_research.md`

## `sources/bpf-next/drivers/net/ethernet/natsemi/Kconfig`
- Purpose: Vendor menu for National Semiconductor drivers plus several specific driver toggles.
- Important symbols/configuration: Exposes `MACSONIC`, `MIPS_JAZZ_SONIC`, `NATSEMI`, `NS83820`, and `XTENSA_XT2000_SONIC`.
- Dependencies: Vary by platform (`MAC`, `MACH_JAZZ`, `PCI`, `XTENSA_PLATFORM_XT2000`).
- Integration role: Build-time switchboard for legacy NatSemi Ethernet families, including the Jazz SONIC platform driver in this subset.
- Risks: None in code terms; this just describes platform gating.
- Study notes: Helpful context that `jazzsonic.c` is one of several SONIC-family drivers, not standalone logic.
