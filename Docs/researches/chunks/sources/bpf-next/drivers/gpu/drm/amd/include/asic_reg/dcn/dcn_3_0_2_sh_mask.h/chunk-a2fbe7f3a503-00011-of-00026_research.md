`dcn_3_0_2_sh_mask.h` is a generated-style register field header for AMD DCN 3.0.2 display hardware. This chunk is entirely preprocessor metadata: `__SHIFT` and `__MASK` macros for packing/unpacking 32-bit MMIO register fields. It covers multiple display pipeline blocks and repeats the same register layouts across hardware instances.

**Purpose**
- Defines bitfield layout constants for display controller programming.
- Lets driver code compose register values without hardcoding bit positions.
- Visible scope is the display output path: formatter, pattern generator, output buffer/pipe, CRC, DSC forward path, performance monitor, ODM input muxing, and OTG timing generation.

**Important symbols/configuration**
- `FMT1_...` through `FMT4_...`: output formatter controls.
  - Clamp ranges: `FMT*_FMT_CLAMP_COMPONENT_{R,G,B}`.
  - Pixel format/subsampling: `FMT*_FMT_CONTROL`.
  - Truncation/dithering/FRC/random seeds: `FMT*_FMT_BIT_DEPTH_CONTROL`, `FMT*_FMT_DITHER_RAND_*_SEED`.
  - 4:2:0 memory power and 4:2:2 edge handling: `FMT*_FMT_MAP420_MEMORY_CONTROL`, `FMT*_FMT_422_CONTROL`.
- `DPG1_...` through `DPG4_...`: display pattern generator state.
  - Enable/mode/range/depth: `DPG*_DPG_CONTROL`.
  - Ramp generation and dimensions: `DPG*_DPG_RAMP_CONTROL`, `DPG*_DPG_DIMENSIONS`.
  - Per-channel colors and segmentation: `DPG*_DPG_COLOUR_*`, `DPG*_DPG_OFFSET_SEGMENT`.
- `OPPBUF*`, `OPP_PIPE*`, `OPP_PIPE_CRC*`: output pixel processor buffering, pipe gating, and per-pipe CRC capture.
- `OPP_TOP_*`, `OPP_ABM_CONTROL`: top-level OPP clock and ABM selection control.
- `DSCRM0_...` through `DSCRM4_...`: DSC forwarding enable/source selection with double-buffer pending state.
- `DC_PERFMON16_...`: programmable perf counter/perf monitor controls, status, counter value selection, interrupt bits.
- `ODM0_...` through `ODM4_...`: OTG input mux/segmentation/data format/clock/memory control for output data merger paths.
- `OTG0_...` and start of `OTG1_...`: timing generator registers.
  - Horizontal/vertical timing: totals, blanking, sync.
  - Dynamic refresh / DRR: `OTG*_OTG_V_TOTAL_*`, `OTG*_OTG_DRR_*`.
  - Stereo/interlace/3D: `OTG*_OTG_STEREO_*`, `OTG*_OTG_INTERLACE_*`, `OTG*_OTG_3D_STRUCTURE_CONTROL`.
  - CRC windows/data, interrupt control, update locks, GSL sync, DSC start position, pipe update status.

**Dependencies and integration role**
- This header depends only on the C preprocessor in the visible chunk.
- Its practical consumers are register access code elsewhere that reads/writes MMIO registers using these `SHIFT`/`MASK` pairs.
- The repeated instance numbering (`1..4`, `0..4`) indicates it feeds per-pipeline programming for multiple formatter/pipe/ODM/OTG blocks.
- Double-buffer pending fields appear across FMT/DPG/DSC/OTG/ODM-related blocks, so these macros are central to synchronized register update sequencing.

**Risks**
- High copy/paste/autogen density: easy for downstream code to use the wrong instance family (`FMT2_` vs `FMT3_`) without compile-time protection.
- Many fields share identical names across instances; namespace safety relies entirely on macro prefixes.
- Incorrect mask/shift pairing would silently corrupt unrelated register fields; this file itself provides no type safety or helpers.
- Timing/CRC/DRR/stereo controls include many status and clear bits; misuse in callers can cause racey display programming or missed pending-state handling.
- This is a partial chunk; OTG1 definitions are truncated here, so behavior for later blocks cannot be assessed from the prompt alone.

**Study notes**
- Read this as a hardware map, not logic: every register typically has `FIELD__SHIFT` and `FIELD_MASK`.
- The file is organized by `// addressBlock:` comments; those are the best anchors for understanding subsystem boundaries.
- Repeated block families suggest templated hardware instances. Study one full family first (`FMT`, `DPG`, `ODM`, `OTG`) before comparing numbered variants.
- The most semantically rich parts in this chunk are `FMT*_FMT_BIT_DEPTH_CONTROL`, `DC_PERFMON16_*`, and `OTG0_*`, because they expose actual display features and update/interrupt behavior rather than simple geometry fields.
