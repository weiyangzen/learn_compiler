# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/smu8_fusion.h

Source group: `group-001593-a128dcde31a7`
Grouped report: `Docs/researches/groups/group-001593-a128dcde31a7_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/smu8_fusion.h`
Purpose: SMU8 fusion/APU clock-table and lightweight scoreboard definitions.

Important symbols/configuration: `SMU8_GfxCuPgScoreboard`, `SMU8_Port80MonitorTable`, power-management bitfield masks for separation/C-state/P-state control, and a hierarchy of breakdown tables: `SMU8_Fusion_ClkLevel`, `Sclk/Lclk/Eclk/Vclk/Dclk/AclkBreakdownTable`, collected under `SMU8_Fusion_ClkTable`.

Dependencies/integration role: depends on `smu8.h`. Unlike SMU7 fusion headers, this file is clock-table-centric and does not define a full DPM policy blob in the visible excerpt.

Risks: many clock domains share the same struct shape, so indexing/mask mismatches are easy; port80 monitoring fields imply optional debug/trace plumbing that must agree with firmware consumers.

Study notes: treat this as a clock decomposition header rather than a full PM framework. The repeated breakdown table pattern suggests firmware consumes fixed-size per-domain arrays with valid masks and max indices.
