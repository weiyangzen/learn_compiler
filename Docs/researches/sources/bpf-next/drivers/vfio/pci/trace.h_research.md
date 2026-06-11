# Research: sources/bpf-next/drivers/vfio/pci/trace.h

Source group: `group-003470-432149da14fc`
Grouped report: `Docs/researches/groups/group-003470-432149da14fc_research.md`

## `sources/bpf-next/drivers/vfio/pci/trace.h`
Purpose: defines VFIO PCI tracepoints for mmap/fault activity on GPU/NPU-related mappings. Important symbols: `TRACE_EVENT` definitions for `vfio_pci_nvgpu_mmap_fault`, `vfio_pci_nvgpu_mmap`, and `vfio_pci_npu2_mmap`, plus trace include path/file settings. Dependencies/integration: uses kernel tracepoint infrastructure and is intended to be included by VFIO PCI sources emitting these events. Study note: this file is pure observability surface; no runtime logic beyond event schema.
