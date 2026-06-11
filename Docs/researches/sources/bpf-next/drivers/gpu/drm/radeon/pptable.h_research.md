# Research: sources/bpf-next/drivers/gpu/drm/radeon/pptable.h

Source group: `group-001781-c36c86c4f679`
Grouped report: `Docs/researches/groups/group-001781-c36c86c4f679_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/pptable.h`
- Purpose: AtomBIOS PowerPlay table schema definitions for Radeon power, thermal, clock, voltage, multimedia, and platform-capability data.
- Important symbols/configuration: `ATOM_PPLIB_POWERPLAYTABLE` and versioned extensions `...TABLE2` through `...TABLE5`; thermal controller/fan structs `ATOM_PPLIB_THERMALCONTROLLER`, `ATOM_PPLIB_FANTABLE*`; platform capability bits `ATOM_PP_PLATFORM_CAP_*`; classification and caps bits for non-clock states; ASIC-specific clock info structs (`R600`, `EVERGREEN`, `SI`, `CI`, `SUMO`, etc.); variable-length state/clock/nonclock arrays; clock-voltage dependency/limit tables; VCE/UVD/SAMU/ACP/PowerTune/PPM tables.
- Dependencies: uses AtomBIOS-style scalar types like `UCHAR`, `USHORT`, `ULONG`, plus `ATOM_COMMON_TABLE_HEADER` and `__counted_by`, all defined elsewhere. Packed with `#pragma pack(1)` because these structs map directly to BIOS blobs.
- Integration role: this is the BIOS/firmware-side schema that Radeon power-management code parses to discover supported states, clocks, voltages, fan behavior, and feature flags.
- Risks: parsing is offset-driven and versioned, so bounds checking matters. Many tables are variable-length but represented with `entries[1]` or flexible members, which is easy to misuse. Consumers must not assume one POWERPLAY table revision or one clock-info layout.
- Study notes: start with `ATOM_PPLIB_POWERPLAYTABLE` base offsets, then follow the revisioned extension fields and capability bits. The later dependency tables explain how BIOS data feeds runtime DPM logic.
