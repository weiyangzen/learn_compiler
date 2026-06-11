# Research: sources/bpf-next/drivers/gpu/drm/radeon/nid.h

Source group: `group-001781-c36c86c4f679`
Grouped report: `Docs/researches/groups/group-001781-c36c86c4f679_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/nid.h`
- Purpose: hardware definition header for Northern Islands era Radeon GPUs. It is almost entirely MMIO register addresses, bitfields, packet encodings, and fixed hardware limits used by the driver to program graphics, VM, memory controller, clock/power, UVD, AUX, PCIe, and async DMA blocks.
- Important symbols/configuration: `CAYMAN_*` capability limits; “golden” address configs like `CAYMAN_GB_ADDR_CONFIG_GOLDEN`; block register groups such as `SRBM_*`, `GRBM_*`, `VM_*`, `MC_*`, `HDP_*`, `SQ_*`, `CP_*`, `UVD_*`; PM4 helpers `PACKET0`, `PACKET2`, `PACKET3` plus many `PACKET3_*` opcodes; DMA packet builders `DMA_PACKET`, `DMA_IB_PACKET`, and `DMA_PACKET_*` opcodes.
- Dependencies: packet helpers depend on externally defined `RADEON_PACKET_TYPE0`, `RADEON_PACKET_TYPE3`, and `REG_SET`. All constants are consumed by C sources that read/write registers or build ring commands.
- Integration role: this is an ABI-like contract with the GPU itself. Higher-level driver code uses these names instead of hardcoded numbers when programming clocks, VM, rings, cache flushes, page tables, and firmware-facing mailboxes.
- Risks: macro namespace is very broad and not namespaced consistently (`ENABLE`, `RESET`, `OVERRIDE` are especially collision-prone). There are repeated definitions such as `MC_SEQ_MISC0` and related fields. Any bitfield mismatch here silently corrupts hardware programming.
- Study notes: read this by subsystem, not top-to-bottom. The most immediately useful areas for command submission are the PM4 packet macros near the end, then CP/DMA registers, then VM/MC definitions for memory management.
