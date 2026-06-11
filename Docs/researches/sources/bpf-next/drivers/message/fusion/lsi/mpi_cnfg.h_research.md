# Research: sources/bpf-next/drivers/message/fusion/lsi/mpi_cnfg.h

Source group: `group-002279-0de8bc909146`
Grouped report: `Docs/researches/groups/group-002279-0de8bc909146_research.md`

## `sources/bpf-next/drivers/message/fusion/lsi/mpi_cnfg.h`
Purpose: master MPI configuration/management ABI header for LSI Fusion devices. It defines the generic config message wire format (`MSG_CONFIG`, `MSG_CONFIG_REPLY`), page headers, page type/address encodings, and a large catalog of config page structs spanning manufacturing, IOC/IO unit, BIOS, SCSI, FC, RAID, LAN, inband, SAS, enclosure, and log pages.

Important symbols/configuration:
- Core headers: `CONFIG_PAGE_HEADER`, `CONFIG_EXTENDED_PAGE_HEADER`, `ConfigPageHeaderUnion`.
- Page classification: `MPI_CONFIG_PAGETYPE_*`, `MPI_CONFIG_EXTPAGETYPE_*`, `MPI_CONFIG_PAGEATTR_*`, `MPI_CONFIG_TYPENUM_MASK`.
- Page addressing ABI: `MPI_*_PGAD_*` masks/shifts for SCSI/FC/SAS/enclosure/physdisk addressing. These are central for encoding `PageAddress` in `MSG_CONFIG`.
- Request/reply verbs: `MPI_CONFIG_ACTION_PAGE_*`.
- Many pages are variable-length via `[] __counted_by(...)` or compile-time fallback macros like `MPI_MAN_PAGE_2_HW_SETTINGS_WORDS`, `MPI_IOC_PAGE_5_HOT_SPARE_MAX`, `MPI_LOG_0_NUM_LOG_ENTRIES`; callers are explicitly told to trust runtime `Header.PageLength`/count fields instead of compile-time maxima.
- Per-page version constants (`MPI_*_PAGEVERSION`) are ABI selectors; several pages also define dense bitfields for flags/settings/status that firmware and driver must interpret identically.

Dependencies:
- Relies on external fixed-width MPI types/macros such as `U8/U16/U32/U64`, `MPI_POINTER`, `SGE_IO_UNION`, `SGE_SIMPLE_UNION`, `MPI_VERSION_FORMAT`, and protocol constants like `MPI_PORTFACTS_PROTOCOL_*`.
- SAS comments explicitly defer some value decoding to `mpi_sas.h`; this file only provides the page shells and some local bit definitions.

Integration role:
- This is the schema layer for config-page transactions used by the Fusion message-passing driver stack. Other code will compose `MSG_CONFIG`, choose a page type/number/address, DMA a page buffer through an SGE, and interpret returned structs according to page version and runtime length.
- It also bridges multiple transport domains under one API: legacy SCSI/FC/LAN plus newer SAS/RAID/enclosure/log pages.

Risks:
- Layout sensitivity is high: comments document byte offsets, but there is no packing attribute here, so ABI correctness depends on the shared typedef model and compiler layout assumptions.
- Duplicate/versioned semantics are easy to misuse: e.g. similar bit names across SCSI/FC/SAS pages are not interchangeable.
- Variable-length pages are a common footgun; many structs only model the prefix, and incorrect reliance on default `*_MAX` macros would truncate real firmware data.
- Some fields appear typo-prone or legacy-constrained (`PrevBootDeviceForm` comment shares offset `1Ch`; `Reseverved2` typo in FC Port 10 base SFP data). These are likely wire-ABI artifacts and should not be “cleaned up” casually.

Study notes:
- Start with `MSG_CONFIG`, page headers, page type/address macros, then the page family relevant to the device class.
- Treat each page struct as firmware ABI, not ordinary C data modeling.
- The long version history is useful context: it shows which pages/flags were extended over time, especially for SAS/RAID features.
