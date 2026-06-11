# Research: sources/bpf-next/drivers/char/agp/ali-agp.c

Source group: `group-001081-23f76bf31dbd`
Grouped report: `Docs/researches/groups/group-001081-23f76bf31dbd_research.md`

## `sources/bpf-next/drivers/char/agp/ali-agp.c`
- Purpose: ALi host-bridge AGP driver covering M1541/M16xx/M168x chipsets.
- Important symbols: ALi config-register offsets, aperture fetch/configure/cleanup helpers, TLB flush, M1541-specific cache-flush/page-allocation hooks, two `agp_bridge_driver` variants (`ali_generic_bridge`, `ali_m1541_bridge`), PCI probe/remove.
- Dependencies: PCI config-space programming, shared AGP backend helpers and global `agp_bridge`.
- Integration role: selects the proper bridge driver for supported ALi chipsets, configures aperture/GATT registers, and hands the bridge to the common AGP backend.
- Risks: heavy use of global singleton `agp_bridge`; device detection mutates human-readable chipset names based on hidden revision byte `0xFB`; chipset-specific cache flush behavior is performance- and correctness-critical.
- Study notes: compare `ali_generic_bridge` vs `ali_m1541_bridge` to see exactly what M1541 overrides.
