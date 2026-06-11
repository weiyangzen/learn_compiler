# Research: sources/bpf-next/drivers/gpu/drm/amd/include/pptable.h

Source group: `group-001575-94d7a1a39f9d`
Grouped report: `Docs/researches/groups/group-001575-94d7a1a39f9d_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/pptable.h`
- Purpose: packed ABI header for AMD PowerPlay tables stored in firmware/BIOS and parsed by the driver. It defines thermal-controller enums, fan tables, power-state tables, clock/voltage dependency tables, multimedia power tables, and related capability flags.
- Important symbols/configuration: `#pragma pack(1)` makes layout exact and is critical for on-disk/on-firmware compatibility. Core structures include `ATOM_PPLIB_POWERPLAYTABLE` through `...TABLE5`, `ATOM_PPLIB_NONCLOCK_INFO`, many clock-info variants (`R600`, `EVERGREEN`, `SI`, `CI`, `SUMO`, `KV`, `CZ`), and variable-length containers using flexible arrays plus `__counted_by(...)`.
- Dependencies: depends heavily on externally defined AtomBIOS-style types and headers, including `UCHAR`, `USHORT`, `ULONG`, `ATOM_COMMON_TABLE_HEADER`, and the compiler support for flexible arrays and `__counted_by`. The header is not self-contained without those type definitions.
- Integration role: this is a binary contract between firmware tables and the kernel power-management code. Offsets like `usStateArrayOffset`, `usClockInfoArrayOffset`, `usFanTableOffset`, and `usExtendendedHeaderOffset` let runtime parsers walk serialized substructures without hardcoding version-specific layouts.
- Risks: this file is layout-sensitive and version-sensitive. Any packing change, wrong field width, or wrong interpretation of offset-based substructures will corrupt parsing. It also mixes many generation-specific table versions, so callers must select the correct structure by revision rather than assuming a single universal format.
- Study notes: the most important reading strategy is to separate fixed headers from pointed-to payloads. The driver likely reads `ATOM_PPLIB_POWERPLAYTABLE*`, checks revision/size, then follows offsets into arrays such as `StateArray`, `ClockInfoArray`, `ATOM_PPLIB_Clock_Voltage_Dependency_Table`, `ATOM_PPLIB_VCE/UVD/SAMU/ACP` tables, and `ATOM_PPLIB_VQ_Budgeting_Table`. The many bitmask macros define the semantic layer above the raw serialized fields.
