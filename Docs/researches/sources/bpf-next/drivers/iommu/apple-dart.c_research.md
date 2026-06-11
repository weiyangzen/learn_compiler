# Research: sources/bpf-next/drivers/iommu/apple-dart.c

Source group: `group-002046-9f57ef50df33`
Grouped report: `Docs/researches/groups/group-002046-9f57ef50df33_research.md`

## `sources/bpf-next/drivers/iommu/apple-dart.c`
Purpose: complete Apple DART IOMMU driver for stream-ID-based translation/bypass/blocked domains, io-pgtable-backed mappings, DT stream discovery, groups, IRQ fault handling, and PM save/restore.

Important symbols/configuration:
- Hardware abstraction: `struct apple_dart_hw` with per-SoC register layout and callbacks; instances `apple_dart_hw_t8103`, `_usb4`, `_t6000`, `_t8110`.
- Per-device state: `struct apple_dart`, including caps (`pgsize`, `ias`, `oas`, `supports_bypass`, `four_level`) and `sid2group[]`.
- Domain state: `struct apple_dart_domain` with `pgtbl_ops`, `stream_maps`, and lazy `finalized` init.
- Stream ownership: `apple_dart_of_xlate()` builds `apple_dart_master_cfg`; `apple_dart_device_group()` merges per-device stream maps into iommu groups.
- Hardware programming helpers: `apple_dart_hw_enable_translation()`, `apple_dart_hw_enable_bypass()`, `apple_dart_hw_disable_dma()`, `apple_dart_hw_set_ttbr()`, invalidate helpers for T8020/T8110.
- Attach paths: paging `apple_dart_attach_dev_paging()`, identity `apple_dart_attach_dev_identity()`, blocked `apple_dart_attach_dev_blocked()`.
- Fault/PM paths: `apple_dart_t8020_irq()`, `apple_dart_t8110_irq()`, suspend/resume save and restore TCR/TTBR state.

Dependencies:
- Linux io-pgtable API, device tree IOMMU translation (`of_xlate`), platform/clk/IRQ APIs, generic iommu group/device registration, optional PCI support for grouping and MSI reserved regions.

Integration role:
- Registers a standalone platform IOMMU driver with identity/blocked/default paging domains.
- Uses stream IDs as the unit of isolation; one device may span up to three DARTs via `MAX_DARTS_PER_DEVICE`.

Risks:
- Domain finalization assumes compatible DART capabilities across all attached streams; mismatched pgsize/IAS are rejected in `of_xlate()`.
- Group merging contains an explicit assumption for Apple PCI topology: same bus not spread across multiple DARTs.
- TLB invalidation is always coarse per-stream map, not range-based.
- Static arrays cap streams-per-device/DART associations; unsupported topologies return errors.

Study notes:
- Read the data structures first. The main mental model is “device -> master_cfg stream maps -> domain stream maps -> TCR/TTBR programming per SID”.
