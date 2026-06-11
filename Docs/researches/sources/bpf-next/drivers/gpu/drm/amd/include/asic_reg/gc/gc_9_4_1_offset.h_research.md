# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_1_offset.h

Source group: `group-001473-e777a6675947`
Grouped report: `Docs/researches/groups/group-001473-e777a6675947_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_1_offset.h`
- Purpose: generated-style register map header for AMD GC 9.4.1 hardware. It assigns MMIO register offsets and `*_BASE_IDX` selectors for multiple graphics-core address blocks such as `gc_grbmdec`, `gc_cppdec2`, `gc_sqdec`, `gc_tcdec`, `gc_gfxudec`, and UTCL2/RLC blocks.
- Important symbols/configuration: every register is a preprocessor constant pair, e.g. `mmGRBM_STATUS` + `mmGRBM_STATUS_BASE_IDX`, `mmTCP_EDC_CNT_NEW` + base index, `mmGRBM_GFX_INDEX` for per-instance/SE/SH targeting, and many ECC/EDC counter registers (`mmSQC_EDC_CNT*`, `mmSQ_EDC_*`, `mmGCEA_EDC_CNT*`, `mmRLC_EDC_CNT*`). `BASE_IDX` distinguishes register spaces; most are `0`, while `gc_gfxudec` and `gc_rlcpdec` entries use `1`.
- Dependencies: pure macro header with no code. It is meant to be included by driver code that performs register reads/writes and by companion mask/shift headers for bitfield packing/unpacking.
- Integration role: this is low-level ABI/tooling data for hardware programming. It provides the numeric contract between source code and the GC 9.4.1 register file, especially for status, scratch, trap, fence, and ECC telemetry registers.
- Risks: wrong offsets or wrong `BASE_IDX` would silently target the wrong register space. The file also contains repeated definitions for `mmTA_EDC_CNT` under two `gc_tpdec` blocks; they are identical here, but duplication increases maintenance and include-order collision risk if generation ever diverges. Names like `mmSCRATCH_REG0` exist both as GRBM scratch regs and gfxu scratch regs with different base indices, so consumers must use the correct pair.
- Study notes: read this as a hardware catalog, not logic. The useful structure is by `addressBlock` comment and base address. For later analysis, pair each `mm...` symbol here with same-named field macros in `gc_9_4_1_sh_mask.h` when present.
