# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_vbt_defs.h

Source group: `group-001669-cf7734d3cdb2`
Grouped report: `Docs/researches/groups/group-001669-cf7734d3cdb2_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_vbt_defs.h`
- Purpose: private VBT/BDB schema header for `intel_bios.c`; it defines packed on-disk/firmware data layouts for Intel display BIOS parsing and explicitly rejects inclusion outside that parser via `_INTEL_BIOS_PRIVATE`.
- Important symbols/configuration: `vbt_header`, `bdb_header`, `enum bdb_block_id`, `child_device_config`, and many block-specific structs (`bdb_general_features`, `bdb_edp`, `bdb_lfp_*`, `bdb_compression_parameters`, etc.). Version comments on fields are critical because the same struct tail is reused across evolving BDB revisions.
- Dependencies: includes `intel_dsi_vbt_defs.h`; relies on kernel bit macros like `BIT_U32()`/`GENMASK()` and `__packed` layout guarantees. The header is ABI-like: offsets and bitfields must match firmware blobs exactly.
- Integration role: serves as the canonical parsing contract between raw VBT bytes and higher-level display setup for ports, panel timing, backlight, DSC/compression, MIPI, VRR-related power features, child device routing, and connector capabilities.
- Risks: heavy use of C bitfields in packed structs is layout-sensitive; parsing must gate on BDB version or fields will be misinterpreted. Several reused IDs or renamed blocks (`BDB_DOT_CLOCK_OVERRIDE_ALM`/`BDB_PSR`) and many “???“ version notes indicate documentation gaps.
- Study notes: start with `enum bdb_block_id`, then `child_device_config`, `bdb_edp`, `bdb_lfp_*`, and `bdb_compression_parameters`; those appear most relevant to modern DP/eDP/DSC bring-up.
