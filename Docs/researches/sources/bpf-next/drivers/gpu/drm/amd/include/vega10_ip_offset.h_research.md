# Research: sources/bpf-next/drivers/gpu/drm/amd/include/vega10_ip_offset.h

Source group: `group-001580-b34f504aa73c`
Grouped report: `Docs/researches/groups/group-001580-b34f504aa73c_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/vega10_ip_offset.h`
- Purpose: generated-style register base map for Vega10 IP blocks. It defines a generic `IP_BASE_INSTANCE`/`IP_BASE` container plus both `static const` tables and per-instance/per-segment preprocessor macros.
- Important symbols/configuration:
  - `MAX_INSTANCE 5`, `MAX_SEGMENT 5` fix the array geometry for all users.
  - One `IP_BASE` object per block (`NBIF_BASE`, `GC_BASE`, `SDMA0_BASE`, `CLK_BASE`, etc.).
  - Macro aliases like `GC_BASE__INST0_SEG1` provide compile-time constants parallel to the struct initializers.
- Dependencies:
  - Uses `__maybe_unused` but does not include the header defining it; callers must reach this file through normal kernel include chains.
  - Uses plain `unsigned int` offsets, so consumers must know the address-space semantics externally.
- Integration role: this is lookup data for register header consumers, ASIC bring-up code, and block-specific drivers that need family-specific base offsets without hardcoding them inline.
- Risks:
  - The file defines generic type names `struct IP_BASE_INSTANCE` and `struct IP_BASE`; including multiple offset headers in one translation unit would cause redefinition conflicts.
  - Several entries are annotated `not exist` or “does not contain registers”; consumers must not assume every declared base is valid hardware.
  - `UVD_BASE`/`VCN_BASE` note that “GLN does not use the first segment”, so segment numbering is not uniformly meaningful across IPs.
- Study notes:
  - `CLK_BASE` is the main multi-instance outlier here, with five populated instances instead of one populated instance with multiple segments.
  - `NBIF_BASE` and `NBIO_BASE`, and `DCE_BASE` and `DCN_BASE`, are duplicated numerically, suggesting compatibility aliases rather than distinct layouts.
