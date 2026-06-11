## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_sh_mask.h`

Partial view of a generated AMD DCN 3.0.0 register-field header. This chunk is almost entirely preprocessor constants defining `__SHIFT` and `__MASK` values for display timing/output-generator registers, plus a small preceding `ODM5_OPTC_*` block. There is no executable logic here; its purpose is to let low-level driver code pack and unpack bitfields when reading or programming MMIO registers.

Important visible symbol families:
- `ODM5_OPTC_INPUT_CLOCK_CONTROL`, `ODM5_OPTC_MEMORY_CONFIG`, `ODM5_OPTC_INPUT_SPARE_REGISTER`: small OPTC/ODM input-side control fields.
- `OTG0_*`, `OTG1_*`, `OTG2_*`: repeated per-instance definitions for three output timing generator blocks, organized by `// addressBlock:` comments.
- Timing geometry: `*_H_TOTAL`, `*_H_BLANK_START_END`, `*_H_SYNC_A*`, `*_V_TOTAL*`, `*_V_BLANK_START_END`, `*_V_SYNC_A*`.
- Variable-refresh / update control: `*_V_TOTAL_CONTROL`, `*_DOUBLE_BUFFER_CONTROL`, `*_VSTARTUP_PARAM`, `*_VUPDATE_PARAM`, `*_VREADY_PARAM`, `*_GLOBAL_SYNC_STATUS`, `*_MASTER_UPDATE_LOCK`, `*_VUPDATE_KEEPOUT`, `*_DRR_*`.
- Trigger / interrupt machinery: `*_TRIGA_*`, `*_TRIGB_*`, `*_FORCE_COUNT_NOW_CNTL`, `*_SNAPSHOT_*`, `*_INTERRUPT_CONTROL`, `*_VERTICAL_INTERRUPT{0,1,2}_*`.
- Scanout / mode features: `*_CONTROL`, `*_INTERLACE_*`, `*_STEREO_*`, `*_3D_STRUCTURE_CONTROL`, `*_GSL_*`, `*_GLOBAL_CONTROL*`.
- Diagnostics / validation: `*_STATUS*`, `*_PIXEL_DATA_READBACK*`, `*_CRC_*`, `*_STATIC_SCREEN_CONTROL`, `*_PIPE_UPDATE_STATUS`, `*_SPARE_REGISTER`.

Dependencies and integration role:
- This header depends only on the C preprocessor, but in practice it is coupled to matching register-address headers and MMIO helpers elsewhere in the AMD display stack.
- Driver code typically combines these constants with read/modify/write macros to encode fields like `value << ...__SHIFT` masked by `...__MASK`.
- The repeated OTG0/1/2 layout shows hardware replication: higher-level display code can apply the same programming model to multiple timing-generator instances by swapping register bases/symbol families.

Risks visible from the chunk:
- High copy/paste density across OTG instances means any generation or transcription bug can silently affect one pipe while leaving others correct.
- Misuse risk is structural: incorrect pairing of `__SHIFT`/`__MASK`, wrong OTG instance, or mixing similarly named fields across blocks can produce hard-to-debug display timing failures.
- This is ABI/hardware-contract material: changing numeric constants would break silicon programming semantics.
- The opening `UT_CLK_GATE_DIS_MASK 0x00000001L` looks truncated and likely lost its `#define` at the chunk boundary; treat it as a chunk artifact, not a standalone valid declaration.

Study notes:
- Read this file as a hardware field dictionary, not as logic.
- The naming convention is consistent: `REGISTER__FIELD__SHIFT` gives bit position; `REGISTER__FIELD_MASK` gives bit coverage.
- The most integration-relevant clusters in this chunk are OTG timing, DRR/double-buffer update control, CRC capture, stereo/3D, and interrupt/status reporting, because those are the areas driver code usually orchestrates dynamically.
