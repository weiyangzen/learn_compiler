# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/arc/gaudi2_arc_common_packets.h

Source group: `group-001000-052dec8fc41a`
Grouped report: `Docs/researches/groups/group-001000-052dec8fc41a_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/arc/gaudi2_arc_common_packets.h`
- Purpose: Gaudi2 ARC-side common constants for ARC CPU identities and ARC memory-region numbering.
- Important symbols/config: anonymous enum listing scheduler ARC IDs, per-subsystem QMAN ARC IDs (TPC/MME/EDMA/PDMA/ROT/NIC), special values `CPU_ID_ALL` and `CPU_ID_INVALID`, and maxima like `CPU_ID_MAX`; `enum arc_regions_t` maps region numbers 0..15 to SRAM/CFG/HBM/DCCM/PCIe/general/LBU address windows with comments describing required extension registers and ARC virtual base addresses.
- Dependencies: standalone.
- Integration role: shared naming for targeting firmware CPUs and programming ARC address translation/region selection.
- Risks: IDs are explicit and hardware-topology-specific; one entry is documented as “Never present”, so consumers must not assume all enum values are realizable devices.
- Study notes: comments are the main value here, because they explain how ARC virtual regions correspond to extension-register programming.
