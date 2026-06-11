# Research: sources/bpf-next/drivers/gpu/drm/radeon/r300_reg.h

Source group: `group-001782-cefb7f16e50b`
Grouped report: `Docs/researches/groups/group-001782-cefb7f16e50b_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/r300_reg.h`
- Purpose: semantic register and packet description header for R300/R500-class 3D engines. Unlike the `*d.h` headers, this one explains pipeline behavior and groups registers by function.
- Important symbols/config:
  - VAP/vertex pipeline: `R300_VAP_*`, `R300_SE_VTE_CNTL`, input routing, program upload, vertex-program instruction encoding.
  - Raster/GB state: `R300_GB_*`, `R300_RS_*`, scissors/cliprects, culling, AA positions.
  - Texture state: `R300_TX_*` registers, formats, wrap/filter modes, offsets, pitch, tiling bits.
  - Fragment program ISA: `R300_PFS_*`, `R300_FPI*` encodings.
  - Render/depth state: `R300_RB3D_*`, `R300_ZB_*`, blending, HyperZ, zmask/hiz.
  - Packet3 constants and primitive encodings near the end.
- Dependencies: consumed by family code such as `r300.c` and `r420.c` when programming the ring or decoding command streams. Many values are intended for direct ring/MMIO writes.
- Integration role: authoritative semantic map for the fixed-function and programmable graphics pipeline. It is the bridge between raw register numbers and higher-level concepts like interpolators, texture formats, shader uploads, and depth compression.
- Risks:
  - The file explicitly marks many fields as “GUESS”, “wild guesses”, or reverse-engineered observations.
  - Some semantics are documented experimentally rather than from vendor specs, so portability across close ASIC variants is uncertain.
  - Duplicate/overlapping definitions with other Radeon headers can cause confusion if mixed casually.
- Study notes:
  - The comments are unusually valuable; they describe packet layout, shader instruction models, clip-space quirks, and texture-state grouping.
  - The repeated `1440` clip/scissor offset and the split TEX/ALU fragment-program model are notable architecture-specific details.
