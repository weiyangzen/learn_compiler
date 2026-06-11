# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/gaudi2.h

Source group: `group-001006-3617432cca70`
Grouped report: `Docs/researches/groups/group-001006-3617432cca70_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/gaudi2.h`
Purpose: hand-authored platform constants for Gaudi2 memory map, BAR layout, topology counts, and key sizing values.

Important symbols/configuration: defines BAR IDs/sizes, CFG/SRAM/flash physical regions, DRAM and host physical ranges, reserved VA ranges for ARC and virtual MSI-X doorbells, MSI-X count (`128`), queue entry size (`QMAN_PQ_ENTRY_SIZE = 16`), maximum ASIDs (`2`), ARC/DCCM sizing, and many engine-count macros (`NUM_OF_PQ_PER_QMAN = 4`, `NUM_OF_CQ_PER_QMAN = 5`, `NUM_OF_ROT = 2`, `NUM_OF_XBAR = 4`, `NIC_NUMBER_OF_MACROS = 12`, etc.).

Dependencies: these constants are the visible bridge between higher-level driver code and the generated register headers. Several generated files in this subset reflect these counts exactly.

Integration role: central static description of Gaudi2 topology and memory layout. Driver code can use it for MMIO/resource discovery, loop bounds, queue sizing, and address validation.

Risks: this file is foundational. Any mismatch between these counts and generated register ranges would cause structural bugs across the driver. Large literal addresses also require careful typing; the file correctly uses `ull` for many 64-bit constants.

Study notes: treat this as the authoritative human-readable summary of the ASIC shape. It is the best anchor for interpreting repeated register families elsewhere in the subset.
