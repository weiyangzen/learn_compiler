# Research: sources/bpf-next/include/scsi/sas.h

Source group: `group-003845-a192675cbf94`
Grouped report: `Docs/researches/groups/group-003845-a192675cbf94_research.md`

## `sources/bpf-next/include/scsi/sas.h`
Purpose: low-level SAS/SMP/SSP/STP protocol constants and packed wire-format structures. Important symbols are SAS address helpers, SMP/SSP function codes, TMF codes, device/protocol enums, link/open-reject enums, FIS layouts, SAS identify frame, SSP headers/IUs, and SMP response payload structs with endian-specific bitfield layouts. Dependencies are minimal kernel type and byteorder headers. Integration role: shared protocol ABI for libsas, transport-SAS, LLDDs, and any code parsing/building SAS frames. Risks/study notes: bitfield layout is explicitly dual-defined for little/big endian and guarded with `#error`; structures are packed and size-/layout-sensitive, so any change is wire-visible; `SAS_ADDR()` assumes aligned `__be64` access semantics through casting.
