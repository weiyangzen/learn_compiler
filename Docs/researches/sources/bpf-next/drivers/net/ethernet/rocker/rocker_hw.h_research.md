# Research: sources/bpf-next/drivers/net/ethernet/rocker/rocker_hw.h

Source group: `group-002633-ae21202c2363`
Grouped report: `Docs/researches/groups/group-002633-ae21202c2363_research.md`

## `sources/bpf-next/drivers/net/ethernet/rocker/rocker_hw.h`
- Purpose: hardware/TLV ABI definition for the Rocker switch ASIC emulator/device.
- Important symbols/configuration: defines return codes, PCI IDs, BAR size, MSI-X vector layout, DMA ring register layout, ring sizes, `struct rocker_desc`, `struct rocker_tlv`, command/event/RX/TX TLV namespaces, OF-DPA table/group encodings, and control/status register offsets.
- Dependencies: consumed by Rocker source files and by `rocker.h`; depends on kernel types and byte-order helpers used by macros such as `ROCKER_GROUP_*`.
- Integration role: this file is the authoritative protocol between host driver and hardware/firmware: command submission, event parsing, RX/TX offload metadata, and OF-DPA object encoding all flow through these enums and structs.
- Risks: it is effectively a UAPI-like internal ABI, so field/macro changes have cross-file impact; group ID macros are dense bit encodings and a visible typo risk exists (`ROCKER_GROUP_VLAN_GET` references `ROCKER_GROUP_VLAN_ID_MASK`/`SHIFT`, while the defined macros use `ROCKER_GROUP_VLAN_MASK`/`SHIFT`).
- Study notes: useful reading order is `struct rocker_desc` -> DMA ring registers -> command/event TLVs -> RX/TX TLVs -> OF-DPA tables/groups -> top-level control registers.
