# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_1_0_enum.h

Source group: `group-001543-c95d03c24aa7`
Grouped report: `Docs/researches/groups/group-001543-c95d03c24aa7_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_1_0_enum.h`

- Purpose: symbolic numeric encodings for SMU protocol constants and GPU hardware field values. Unlike the address header, this one defines semantic value domains with macros and `typedef enum`.
- Important symbols/configuration:
  - Firmware/protocol constants: `SMC_MSG_*` message IDs, `SMC_VERSION_MAJOR/MINOR`, `SMC_HEADER_SIZE`, `ROM_SIGNATURE`.
  - Address/config range constants: `CG_SRBM_*`, `RCU_*`, key address ranges.
  - Large enum families for surface/tiling/layout (`ArrayMode`, `PipeConfig`, `NumBanks`, `MicroTileMode`, `TileSplit`), data formats (`ColorFormat`, `SurfaceFormat`, `BUF_DATA_FORMAT`, `IMG_DATA_FORMAT`, numeric-format enums), depth/stencil/export formats, cache/perfmon policies, and debug block identifiers.
- Dependencies/integration role: these values are the semantic side of the hardware ABI. Driver code uses them when programming register bitfields, building firmware tables/messages, or decoding hardware dumps. The debug-block enums are especially useful for tooling that maps sampled/debugged block IDs back to engine names.
- Notable structure:
  - Multiple debug ID namespaces coexist: `DebugBlockId`, `DebugBlockId_OLD`, and compressed `BY2/BY4/BY8/BY16` variants.
  - Surface/image/buffer format enums are similar but not interchangeable; each namespace reflects a distinct hardware field encoding.
  - Many enums include `RESERVED_*` entries, signaling stable numeric slots that must not be repurposed casually.
- Risks:
  - Similar-looking enums with overlapping numbers make mixups easy; using `SurfaceFormat` where an `IMG_DATA_FORMAT` is expected can silently encode the wrong hardware value.
  - The old and reduced debug-ID tables can be confused with the main table, especially in trace or perf tooling.
  - C enums default to `int`; code should not assume packed/serialized enum layout matches on-wire/on-register layout without explicit field handling.
- Study notes: organize reading by subsystem rather than top-to-bottom. Start with `SMC_MSG_*` for firmware interaction, then the tiling/format enums for memory layout, then the debug/perf enums. Pay attention to subtle distinctions such as `BUF_*` vs `IMG_*` format encodings and full vs reduced debug block ID spaces.
