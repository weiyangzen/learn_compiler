## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_sh_mask.h`

Partial view of an AMD GPU ASIC register bitfield mask header for GC 11.0.3. The chunk defines C preprocessor constants for register field shifts and masks, grouped by hardware `addressBlock` comments. It contains no functions, types, storage, or runtime logic; its role is ABI-adjacent hardware interface metadata used by driver code to compose, decode, and test 32-bit register values.

Important visible symbol families:

- Geometry/front-end and UTCL1 control: `WD_CNTL_STATUS`, `WD_UTCL1_CNTL`, `IA_UTCL1_CNTL`, `WD_UTCL1_STATUS`, `IA_UTCL1_STATUS`, `VGT_SYS_CONFIG`, `GE_RATE_CNTL_*`, `GE_PRIV_CONTROL`, `VGT_RESET_DEBUG`.
- Shader queue/config/debug: `SQ_CONFIG`, `SQC_CONFIG`, `LDS_CONFIG`, `SQ_RANDOM_WAVE_PRI`, `SQ_DSM_CNTL*`, `SQ_CMD`, `SQ_IND_INDEX`, `SQ_WATCH[0-3]_*`, `SQC_MISC_CONFIG`.
- Shader export/SPI/SX debug: many `SX_DEBUG_BUSY*` masks, `SX_DEBUG_1`, `SPI_DEBUG_BUSY`, `SPI_*LIFETIME*`, `SPI_LB_*`, `SPI_GDS_CREDITS`, trap-screen base/min registers.
- Texture processor: `TD_CNTL`, `TA_CNTL`, `TA_CNTL_AUX`, `TA_STATUS`, scratch/status/control fields.
- Global Data Share: `GDS_CONFIG`, `GDS_CNTL_STATUS`, protection fault registers, EDC counters, DSM/error-injection controls.
- Depth buffer/render backend: `DB_DEBUG*`, stutter controls, FIFO depths, watermarks, credit limits, exception controls.

Dependencies are purely preprocessor-level. Consumers must include the companion address/register-offset header or otherwise know register addresses; this file only supplies field positions and masks. The naming convention is consistent: `REGISTER__FIELD__SHIFT` gives bit position and `REGISTER__FIELD_MASK` gives the already-positioned bit mask, usually with `L` suffix.

Integration role: this header lets AMD DRM code set or inspect hardware fields without hard-coded magic numbers. It is especially relevant to low-level initialization, debugging, fault reporting, clock/power gating toggles, performance counters, and hardware workarounds.

Risks and caveats:

- This chunk begins mid-definition and ends truncated at `DB_DEBUG5__DISABLE_TILE_CACHE_PREFETCH__SHIFT`, so the file cannot be fully understood from this excerpt alone.
- Many fields are debug, reset, clock-gating, cache, fault, or error-injection controls; incorrect use could disable optimizations, mask faults, inject errors, or alter GPU pipeline behavior.
- Several registers use full-width masks such as `0xFFFFFFFFL`; consumers need correct integer width handling.
- Repeated patterned registers, such as `SQ_WATCH0` through `SQ_WATCH3` and `SPI_WF_LIFETIME_*`, are easy to misuse by copy/paste if index-specific behavior exists elsewhere.

Study notes: read this as generated hardware documentation encoded for C. The key skill is pairing each `_MASK` with its `_SHIFT` and using existing driver helpers for field packing/extraction rather than open-coded shifts. Address-block comments are useful landmarks: `gc_sqdec` for shader queue/SQC, `gc_shsdec` for SPI/SX shader interface, `gc_tpdec` for texture, `gc_gdsdec` for GDS, and `gc_rbdec` for render/depth backend.
