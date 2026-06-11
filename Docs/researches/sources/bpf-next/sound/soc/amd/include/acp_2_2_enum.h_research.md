# Research: sources/bpf-next/sound/soc/amd/include/acp_2_2_enum.h

Source group: `group-004264-9f94a55703a0`
Grouped report: `Docs/researches/groups/group-004264-9f94a55703a0_research.md`

## `sources/bpf-next/sound/soc/amd/include/acp_2_2_enum.h`
Purpose: symbolic value layer for ACP 2.2 and adjacent AMD graphics/addressing concepts. It defines enums used to program packed register fields without hardcoding numeric literals.

Important symbols/configuration:
- `DebugBlockId` plus `_BY2/_BY4/_BY8/_BY16` provide debug/perf block identifiers at multiple aggregation granularities.
- Surface/tile/addressing enums include `SurfaceEndian`, `ArrayMode`, `PipeTiling`, `BankTiling`, `RowTiling`, `PipeConfig`, `NumBanks`, `BankWidth`, `MacroTileAspect`, `MicroTileMode`, and related address-config enums.
- Format enums cover `DepthFormat`, `ZFormat`, `StencilFormat`, `ColorFormat`, `SurfaceFormat`, `BUF_DATA_FORMAT`, `IMG_DATA_FORMAT`, `BUF_NUM_FORMAT`, and `IMG_NUM_FORMAT`.
- Perf/memory/power enums include `PERFMON_COUNTER_MODE`, `PERFMON_SPM_MODE`, `MTYPE`, and the `MEM_PWR_*` controls.

Dependencies and integration role:
- Complements the address and mask headers by naming legal field encodings for register writes.
- Some enums are ACP-audio-relevant (`MEM_PWR_*`), while many are generic AMD IP/address-library concepts; visible code suggests this header is broader than only ACP audio control.

Risks:
- The file mixes several semantic domains, so consumers need strong knowledge of which enum belongs to which register field.
- Reserved/unused values are explicitly present; using them accidentally would still compile.
- C `enum` types are not width-constrained, so ABI-sensitive packing must be handled elsewhere.

Study notes:
- Treat it as a reference catalog, not control flow.
- The most practical clusters for ACP work are debug IDs, memory/power enums, and any format/tile enums referenced by register-field packing code in other files.
