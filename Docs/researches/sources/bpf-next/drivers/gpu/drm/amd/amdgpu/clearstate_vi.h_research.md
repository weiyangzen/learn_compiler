# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/clearstate_vi.h

Source group: `group-001335-864454a18fea`
Grouped report: `Docs/researches/groups/group-001335-864454a18fea_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/clearstate_vi.h`
- Purpose: Volcanic Islands clear-state defaults; structurally close to `clearstate_si.h` and `clearstate_gfx9.h`, but with VI-specific register coverage and counts.
- Important symbols/config: `vi_SECT_CONTEXT_def_[1..7]` define default depth/scissor/viewport/PS input/GS/tess/streamout/color state. It includes high address coherency bases, `CB_DCC_CONTROL`, and per-MRT DCC base fields. Extent counts are `212`, `274`, `6`, `157`, `2`, `1`, and `233`.
- Dependencies: same clear-state metadata types and constants; no include guard shown.
- Integration role: supplies `vi_cs_data` for the common clear-state consumer. The layout tracks generation-specific register holes and new fields while preserving the same sectioning pattern.
- Risks: VI and SI are visually very similar, so subtle changes such as `TA_BC_BASE_ADDR_HI`, DCC-related entries, or extent lengths can be missed in review. Sparse `HOLE` regions mean comments are the only local mapping aid.
- Study notes: VI looks like the bridge from SI toward GFX9: still broad and table-driven, but with more compression/cache-related fields and 64-bit register address handling.
