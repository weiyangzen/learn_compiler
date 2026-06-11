# Research: sources/bpf-next/drivers/scsi/megaraid/megaraid_sas_fusion.h

Source group: `group-003234-2ca2f2b6edd4`
Grouped report: `Docs/researches/groups/group-003234-2ca2f2b6edd4_research.md`

## `sources/bpf-next/drivers/scsi/megaraid/megaraid_sas_fusion.h`

- Purpose: firmware-facing ABI/layout header for Fusion MegaRAID controllers. It defines request/reply descriptors, RAID context formats, RAID-map layouts, task-management messages, stream/load-balance metadata, and the driver’s `fusion_context`.
- Important symbols/config:
  - Controller/queue constants: `MEGA_MPI2_RAID_DEFAULT_IO_FRAME_SIZE`, `MAX_MSIX_QUEUES_FUSION`, `RDPQ_MAX_INDEX_IN_ONE_CHUNK`, descriptor flag values, IOC init constants.
  - RAID context ABI: legacy `struct RAID_CONTEXT` and Ventura/G35 `struct RAID_CONTEXT_G35`, plus helpers `set_num_sge()`, `get_num_sge()`, `is_stream_detected()`.
  - Firmware message layouts: `MPI2_RAID_SCSI_IO_REQUEST`, `MPI2_IOC_INIT_REQUEST`, request/reply descriptor unions, task-management request/reply structs.
  - RAID topology/map types: `MR_LD_RAID`, `MR_LD_SPAN_MAP`, `MR_FW_RAID_MAP`, `MR_FW_RAID_MAP_EXT`, `MR_FW_RAID_MAP_DYNAMIC`, `MR_DRV_RAID_MAP`.
  - Driver runtime state: `struct megasas_cmd_fusion`, `struct LD_LOAD_BALANCE_INFO`, `LD_SPAN_INFO`, `struct fusion_context`.
- Dependencies visible here:
  - Relies on kernel endian types, packing/flexible-array helpers, and bitfield layout conventions.
  - Shared by both fast-path mapping code and fusion controller runtime code.
- Integration role:
  - Defines the binary contract for DMA buffers sent to firmware and parsed from firmware.
  - Centralizes controller-generation feature flags and data structures needed across the driver.
  - `fusion_context` is the owning container for command pools, reply queues, RAID maps, and derived per-LD state.
- Risks:
  - Many structs are ABI-critical: bitfields, `__packed`, endianness annotations, and overlay unions must match firmware exactly.
  - Multiple RAID-map formats coexist; callers must choose the correct size/count rules.
  - Macro-heavy flag packing (`span_arm`, `routing_flags`, `raid_flags`, stream bits) is compact but hard to validate by inspection.
- Study notes:
  - Learn the two RAID context formats first; much of the `.c` branching is “legacy vs G35/Ventura”.
  - Keep the three RAID-map families straight: legacy flexible `MR_FW_RAID_MAP`, fixed-size `EXT`, and descriptor-driven `DYNAMIC`.
  - `fusion_context` is the quickest way to understand what persistent state the runtime actually owns.
