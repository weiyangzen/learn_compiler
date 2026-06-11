# Research: sources/bpf-next/drivers/scsi/mpt3sas/mpi/mpi2_cnfg.h

Source group: `group-003240-e90f9eb9bccd`
Grouped report: `Docs/researches/groups/group-003240-e90f9eb9bccd_research.md`

## `sources/bpf-next/drivers/scsi/mpt3sas/mpi/mpi2_cnfg.h`

Defines the MPI2/MPI2.5/MPI2.6 configuration-plane ABI for `mpt3sas`: config page headers, page-address encodings, config request/reply messages, and a very large catalog of config page payloads for manufacturing, IO unit, IOC, BIOS, RAID, SAS, enclosure, Ethernet, log, and PCIe domains. This is the core schema the driver uses to read/write controller state and topology.

Important symbols and configuration:
- `MPI2_CONFIG_PAGE_HEADER`, `MPI2_CONFIG_EXTENDED_PAGE_HEADER`, and `MPI2_CONFIG_REQUEST` / `MPI2_CONFIG_REPLY` are the common wire-format primitives.
- Page typing is split between `PageType` (`MPI2_CONFIG_PAGETYPE_*`) and `ExtPageType` (`MPI2_CONFIG_EXTPAGETYPE_*`), with per-page `*_PAGEVERSION` constants used as ABI/version guards.
- Page addressing is bitfield-driven (`MPI2_*_PGAD_FORM_*`, `*_MASK`, `*_SHIFT`), so callers construct `PageAddress` manually for RAID, SAS, Ethernet, PCIe switch/device/link, etc.
- Many payloads are variable-length via flexible arrays or compile-time maxima with runtime count fields (`NumPhys`, `NumSensors`, `NumGroups`, `NumLogEntries`, `NumElements`); the header comments explicitly require runtime length checks.
- Cross-generation deltas are embedded directly in macros and structs: `MPI25_*` and `MPI26_*` add SAS 12G/22.5G, PCIe/NVMe pages, newer power-management flags, enclosure flags, and PCIe 32 GT/s link rate.

Dependencies and integration role:
- Relies on external base types and unions not defined here, especially `U8/U16/U32/U64`, `MPI2_VERSION_UNION`, `MPI2_SGE_IO_UNION`, plus device-info macros referenced from `mpi2_sas.h`, `mpi2_pci.h`, and SGL/LUN macros from `mpi2.h`.
- This header is ABI-sensitive: users of these structs are expected to DMA or copy them directly to/from firmware-managed config pages, not reinterpret them loosely.

Risks:
- Layout correctness is critical; there is no packing annotation here, so correctness depends on the shared MPI type model matching firmware expectations.
- Several visible offset/comment inconsistencies are worth treating cautiously during study:
  - `MPI2_CONFIG_PAGE_BIOS_2.CurrentBootDevice` is commented at `0x58`, overlapping `CurrentBootDeviceForm`; likely a documentation/maintenance bug.
  - `MPI2_CONFIG_PAGE_SASIOUNIT16` lists both `NonFastPathRequestStarts` and `NonFastPathHostCompletions` at `0x30`.
  - PCIe Switch Page 1 has “Flags field” defines but no `Flags` member in the struct.
- The file mixes protocol generations in one namespace; using `MPI25_*`/`MPI26_*` fields on older hardware would be an integration mistake.

Study notes:
- Read this as a wire-schema reference, not algorithmic code.
- Start with the common header/request structs, then page-address macros, then only the page families relevant to a call path.
- Track flexible-array pages carefully: the runtime count fields are semantically part of the ABI contract.
