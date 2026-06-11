## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_sh_mask.h`

Partial-view notes for a generated-style DCE 12.0 register-field mask header. This chunk is pure preprocessor data: `__SHIFT` and `__MASK` constants that describe hardware register layouts for several display pipeline blocks. No functions or types appear here; the file’s value is as a hardware ABI map for MMIO programming.

**Purpose**
- Encodes bit positions and masks for DCE 12.0 display-engine registers.
- The visible slice spans multiple address blocks, not one subsystem only: `FMT5`, `UNP0`, `LBV0`, `SCLV0`, `COL_MAN0`, `DCFEV0`, `DC_PERFMON11`, `DMIFV_PG0`, `BLNDV0`, and `CRTCV0`.
- This is binary-tooling-relevant source: every constant here must match silicon documentation exactly.

**Important symbols / visible configuration areas**
- `FMT5_*`: formatter controls for bit depth, dithering seeds, clamp, CRC, stereo, and 4:2:0 blank timing. Example clusters: `FMT5_FMT_BIT_DEPTH_CONTROL__*`, `FMT5_FMT_CRC_CNTL__*`.
- `UNP0_UNP_*`: graphics surface fetch/unpack programming. Covers enable/control, tiling/layout (`GRPH_DEPTH`, `GRPH_ARRAY_MODE`, `GRPH_PIPE_CONFIG`), endian/crossbar swap, primary/secondary surface addresses, pitches, viewport/start/end coordinates, update locks, DVMM/PTE controls, page-flip interrupts, CRC, rotation.
- `LBV0_LBV_*`: line-buffer format/memory sizing, vline/vblank interrupts, keyer colors, urgency/buffer fullness telemetry.
- `SCLV0_SCLV_*`: scaler coefficient RAM programming, tap counts, auto/manual ratio control, horizontal/vertical scale ratios and init phases, viewport and overscan windows, update/lock bits.
- `COL_MAN0_*`: color-management pipeline. Input/output CSC matrices, prescale, denorm/clamp, regamma LUT programming, input gamma/degamma, gamut remap, FIFO error reporting.
- `DCFEV0_*`: display frontend clock gating, soft reset, memory power controls/status, flush controls.
- `DC_PERFMON11_*`: performance-counter selection, run/stop policy, interrupt state, readback.
- `DMIFV_PG0_DPGV*_*`: DMIF pipe arbitration, urgency/stutter/NB-PState watermark controls for at least two pipes (`DPGV0`, `DPGV1`).
- `BLNDV0_*`: blender global gain/alpha/stereo controls, update locks, underflow interrupt, cross-block v-update lock status.
- `CRTCV0_*`: timing-generator/CRTC timing registers: totals, blank/sync windows, trigger inputs, master enable, interlace/stereo/test pattern, CRC windows/data, vertical interrupts, external timing sync.

**Dependencies visible from the code**
- Depends only on the C preprocessor in this chunk.
- Practical consumers must combine these masks with matching register-address definitions and register read/write helpers, but those are not shown here.
- Naming shows heavy cross-block coupling: update/lock and interrupt fields align with display pipeline sequencing across fetch, scaler, blender, color, and CRTC blocks.

**Integration role**
- Used by low-level AMD DRM display code to compose register values like `(value << __SHIFT) & __MASK` and to extract status bits from hardware.
- The chunk reflects the pipeline order clearly: fetch/unpack (`UNP0`) -> line buffer (`LBV0`) -> scaler (`SCLV0`) -> color management (`COL_MAN0`) -> blender (`BLNDV0`) -> timing generator (`CRTCV0`), with frontend/power/perf/DMIF support blocks around it.
- `*_UPDATE`, `*_UPDATE_LOCK`, `*_DOUBLE_BUFFER_CONTROL`, and interrupt/status registers indicate these blocks are programmed with frame-safe double-buffered sequencing rather than arbitrary immediate writes.

**Risks**
- Manual edits are high risk: one wrong mask/shift silently corrupts hardware programming.
- Many fields come in parallel variants (`_L`/`_C`, `_A`/`_B`, primary/secondary, top/bottom, pipe0/pipe1); mixing luma/chroma or bank/tile variants would be easy.
- Surface address fields are split across low/high registers and often aligned (`...ADDRESS_L` uses `SHIFT 0x8` / mask `0xFFFFFF00L`), so callers must preserve address granularity.
- Update-lock and pending/taken bits (`UNP0_UNP_GRPH_UPDATE__*`, `SCLV0_SCLV_UPDATE__*`, `BLNDV0_BLNDV_UPDATE__*`, `CRTCV0_CRTCV_DOUBLE_BUFFER_CONTROL__*`) imply ordering hazards if software writes fields without respecting latch timing.
- Color/gamma/regamma sections are dense and repetitive; LUT programming bugs are likely if channel order or mode bits are mishandled.
- Power/clock-gating and soft-reset macros in `DCFEV0_*` are operationally dangerous if toggled out of sequence.

**Study notes**
- Read by block, not linearly. The `// addressBlock:` comments are the real structure.
- Treat every `__SHIFT`/`__MASK` pair as a field definition; repeated register prefixes identify one register’s schema.
- The most semantically important clusters in this slice are the ones that control synchronization and atomicity: `*_UPDATE*`, `*_INTERRUPT*`, `*_CRC*`, `*_MEM_PWR_*`, and `*_CLOCK_CONTROL`.
- For display bring-up/debug, the most informative status groups visible here are `UNP0_UNP_GRPH_INTERRUPT_STATUS`, `LBV0_LBV_*_STATUS`, `COL_MAN0_*_FIFO_ERROR`, `DCFEV0_*_MEM_PWR_STATUS`, `DC_PERFMON11_*`, and `CRTCV0_CRTCV_STATUS*`.
- Because this is a partial chunk, the visible content should be treated as a register-field catalog subset, not a complete model of the full header.
