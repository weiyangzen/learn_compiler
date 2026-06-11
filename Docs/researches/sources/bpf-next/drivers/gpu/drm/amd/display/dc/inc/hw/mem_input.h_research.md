# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/hw/mem_input.h

Source group: `group-001432-42b8d0a2f757`
Grouped report: `Docs/researches/groups/group-001432-42b8d0a2f757_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/hw/mem_input.h`
- Purpose: abstraction for front-end memory input/HUBP programming, VM setup, watermarks, cursor, and flip handling.
- Important symbols: watermark structs (`dcn_watermarks`, `union dcn_watermark_set`, `dce_watermarks`), `mem_input`, VM aperture/context structs, and the large `mem_input_funcs` vtable.
- Dependencies/integration: includes high-level `dc.h`, graph object IDs, DML display-mode register structs, and DML2 DCHUB watermark register types; this is a bridge between mode-calculation output and hardware programming.
- Risks/study notes: the unioned watermark representation changes shape across generations (`legacy` vs `dcn4x`), so callers must know which variant is valid; flip/address programming and VM programming are heavily stateful and prone to race or stale-address bugs.
