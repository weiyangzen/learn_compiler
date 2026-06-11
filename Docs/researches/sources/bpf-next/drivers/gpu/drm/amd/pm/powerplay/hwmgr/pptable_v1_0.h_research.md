# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/pptable_v1_0.h

Source group: `group-001585-3a265e9f0a8a`
Grouped report: `Docs/researches/groups/group-001585-3a265e9f0a8a_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/pptable_v1_0.h`
- Purpose: packed ABI definition for Tonga/Fiji/Polaris PowerPlay table v1.0 layouts as read from VBIOS/AtomBIOS.
- Important symbols/config:
  - Capability and classification bit macros such as `ATOM_TONGA_PP_PLATFORM_CAP_*`, `ATOM_PPLIB_CLASSIFICATION_*`, `ATOM_Tonga_TABLE_REVISION_TONGA`.
  - Core top-level table `ATOM_Tonga_POWERPLAYTABLE` with offsets to all subtables.
  - Packed subtable structs for state arrays, SCLK/MCLK dependencies, PCIe tables, MM dependencies, voltage lookup tables, fan/thermal controller tables, PowerTune/PPM/hard-limit/GPIO tables.
  - Revision-polymorphic variants: Tonga vs Fiji vs Polaris fan and PowerTune tables, Tonga vs Polaris SCLK/PCIe tables.
- Dependencies: `#pragma pack(push, 1)` and `hwmgr.h`; this is binary-layout-critical and tightly coupled to little-endian field decoding in parser code.
- Integration role: canonical schema consumed by `process_pptables_v1_0.c`; offsets and `ucRevId` gates drive parser branching for ASIC-family differences.
- Risks: raw offset-based parsing means any structure drift or wrong revision interpretation is fatal. Several names/types reflect firmware history rather than C clarity (`usPCIELaneWidth` is `UCHAR`, many reserved fields), so consumers must trust layout over naming.
