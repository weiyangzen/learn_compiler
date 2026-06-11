## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_sh_mask.h`

Partial chunk of a generated-style AMDGPU register bitfield header for GC 9.0 shader/graphics registers. It defines C preprocessor constants for register field shifts and masks, using the pattern `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. The chunk begins and ends mid-file, so header guards, includes, generation metadata, and surrounding register groups are not visible.

Purpose: provide symbolic bit positions and masks for programming AMD GC 9.0 graphics hardware registers. Callers can compose, extract, and validate packed 32-bit register values without hardcoding bit constants.

Important visible register groups include:

- VGT geometry/input assembly state: `VGT_GS_MODE`, `VGT_GS_ONCHIP_CNTL`, `VGT_SHADER_STAGES_EN`, `VGT_LS_HS_CONFIG`, `VGT_TF_PARAM`, `VGT_STRMOUT_*`, `VGT_DMA_*`, `VGT_PRIMITIVEID_*`, `VGT_GS_*`.
- PA/SC rasterization and sample state: `PA_SC_MODE_CNTL_0`, `PA_SC_MODE_CNTL_1`, `PA_SC_AA_CONFIG`, `PA_SC_AA_SAMPLE_LOCS_*`, `PA_SC_AA_MASK_*`, `PA_SC_BINNER_CNTL_*`, `PA_SC_CONSERVATIVE_RASTERIZATION_CNTL`, `PA_SC_NGG_MODE_CNTL`.
- DB depth/stencil related state: `DB_HTILE_SURFACE`, `DB_SRESULTS_COMPARE_STATE*`, `DB_PRELOAD_CONTROL`, `DB_ALPHA_TO_MASK`.
- CB color buffer render target state: repeated `CB_COLOR0` through `CB_COLOR7` families for base addresses, view, info, attributes, DCC control, CMASK/FMASK/DCC metadata bases, and clear words.
- CP command processor/status/control state under visible `addressBlock: gc_gfxudec`: EOP addresses/data/fences, streamout counters, pipe stats, scratch registers, append/atomic preop registers, semaphore wait/signal addresses, DMA controls, coherency controls, IB/ring offsets/bases/sizes, and completion/predicate/metadata/indirect draw/dispatch address fields.

Dependencies are purely preprocessor-level: this chunk declares constants only, with no functions, types, includes, or runtime logic visible. It is intended to be included by AMDGPU driver C sources or other generated register headers that already know the register addresses and use these masks for MMIO/register packet programming.

Integration role: this file is ABI/binary-tooling relevant because these constants encode hardware register layouts. Any change to a shift or mask changes the bitstream sent to the GPU command processor or written to MMIO/context registers. The repeated `CB_COLORn_*` blocks show a consistent render-target slot layout, while CP address fields expose alignment requirements through low-address masks such as `0xFFFFFFFCL`, `0xFFFFFFF8L`, and shifts of `0x2`, `0x3`, or `0x5`.

Risks:

- These definitions are easy to misuse manually: values must be shifted before masking, and fields with full-width masks such as `0xFFFFFFFFL` have no spare bits for validation.
- Several names include `RESERVED`, `DEPRECATED`, or `OBSOLETE`; code should avoid assigning semantic meaning beyond the visible field names.
- Some macro names are awkward by construction, e.g. `PA_SC_MODE_CNTL_1__KILL_PIX_POST_DETAIL_MASK_MASK` and `VGT_STRMOUT_CONFIG__RAST_STREAM_MASK_MASK`, where the field itself contains `MASK`.
- Address high fields are often only 16 bits or 8 bits, so callers must match the hardware address granularity and split addresses correctly.
- Because the chunk starts/ends mid-file, do not assume this is a complete register set or that all related address macros are visible here.

Study notes: read this as hardware data, not algorithmic code. Group macros by register prefix, then pair each `__SHIFT` with the matching `_MASK`. The most useful learning path is to trace one subsystem at a time: VGT for draw/topology setup, PA/SC for rasterization/MSAA/binning, CB for color render target layout and compression metadata, and CP for command processor DMA, fences, counters, coherency, and indirect buffer control.
