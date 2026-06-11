# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/goya.h

Source group: `group-001012-28ad89a43956`
Grouped report: `Docs/researches/groups/group-001012-28ad89a43956_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/goya.h`
Core Goya platform constants: PCI BAR IDs/sizes, CFG/SRAM/HOST address windows, DRAM base, MSI-X entry count, queue entry size, ASID count, protection-bit offset, DMA/TPC/MME counts. This is the architectural configuration header that other driver code will use to size mappings, enumerate engines, and interpret hardware layout. Risks/study notes: values here are ABI-defining for resource management; `TPC_MAX_NUM 8` aligns with the per-instance register headers and async-event enum coverage.
