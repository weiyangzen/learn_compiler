# Research: sources/bpf-next/drivers/gpu/drm/msm/registers/adreno/a3xx.xml

Source group: `group-001722-b9c7e2f9c23c`
Grouped report: `Docs/researches/groups/group-001722-b9c7e2f9c23c_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/registers/adreno/a3xx.xml`
- Purpose: XML register database for Adreno A3xx GPUs. Compared with A2xx, it reflects a more modular pipeline split: RBBM, CP, GRAS, RB, PC, HLSQ, VFD, VPC, SP, TPL1, UCHE, VBIF, and VSC all have explicit register coverage.
- Dependencies/configuration: imports the same shared XMLs and uses many cross-file types from common definitions (`adreno_compare_func`, `adreno_stencil_op`, `adreno_rb_depth_format`, `a3xx_threadsize`, `a3xx_regid`, `a3xx_render_mode`, `a3xx_msaa_samples`, `a3xx_color_swap`, `vgt_draw_initiator`). It also follows `rules-fd.xsd`.
- Important symbols:
  - Core enums define generation ABI for vertex fetch/decoding (`a3xx_vtx_fmt`), texture/image formats (`a3xx_tex_fmt`, `a3xx_color_fmt`), tiling (`a3xx_tile_mode`), state block IDs, cache ops, interpolation/replacement modes, and perf counters per hardware block.
  - `domain name="A3XX"` is the main register map and includes:
    - RBBM status/interrupt/perfcounter plumbing, including `A3XX_INT0` bitset.
    - CP firmware/protection/fault registers.
    - GRAS clip/viewport/point/poly/raster state.
    - RB MRT/depth/stencil/copy/resolve state.
    - PC/VGT binning and primitive control.
    - HLSQ shader control and compute (`CL`) launch state.
    - VFD fetch/decode instructions and threading thresholds.
    - VPC varying interpolation/replacement packing.
    - SP VS/FS object layout, lengths, outputs, private memory, and shader control.
    - TPL1 texture state base pointers, UCHE cache invalidate/perf, VBIF QoS/perf, VSC binning.
  - `A3XX_TEX_SAMP` models sampler dwords; `A3XX_TEX_CONST` models texture constant dwords. This split matches the hardware’s separate sampler/texture objects.
- Integration role: this file is effectively the generation-specific register ABI for A3xx command emission, state setup, shader binding, texture binding, binning, and diagnostics. The presence of compute-launch and shader object metadata makes it useful beyond graphics-only state packing.
- Risks/quirks:
  - Many comments admit guessed widths/semantics or blob-derived understanding, for example `GRAS_SC_CONTROL`, `RB_COPY_CONTROL`, `UCHE_CACHE_INVALIDATE*`, and several “UNKNOWN_*” registers.
  - The file contains several “always set to” notes and reverse-engineered behavioral comments; these are strong hints that some fields are operationally necessary even if not fully understood.
  - A3xx uses many packed register-ID fields (`a3xx_regid`) and instruction/count fields; off-by-one or unit mistakes here would break shader linkage or attribute decode.
  - Texture/RT state uses multiple packed units and alignments (`PITCHALIGN`, `shr=` fields, GMEM-relative bases), so tooling must distinguish byte strides from shifted hardware units.
- Study notes:
  - The architectural jump from A2xx is visible in the explicit block separation: `HLSQ`, `VFD`, `VPC`, `SP`, `UCHE`, and `VBIF` are first-class instead of being folded into broader SQ/TC-style groupings.
  - The sampler/texture split is clearer here than in A2xx: `A3XX_TEX_SAMP` handles filtering/clamp/LOD, while `A3XX_TEX_CONST` handles format, layout, dimensions, pitch, and base-index indirection.
  - Comments around binning (`VSC_PIPE`, `VSC_BIN_CONTROL`, `RB_LRZ_VSC_CONTROL`, `PC_VSTREAM_CONTROL`) are useful for understanding tile assignment and GMEM workflow, not just raw register layout.
