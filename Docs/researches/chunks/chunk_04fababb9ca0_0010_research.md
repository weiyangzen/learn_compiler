# Chunk Research: chunk_04fababb9ca0_0010

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_sh_mask.h`  
Line range: 22354-24849

## Scope

This chunk is a generated-style register shift/mask segment for AMD DCE 12 display hardware. It contains only C preprocessor definitions for register bit fields; there are no functions, structs, enums, executable statements, storage definitions, or include directives in this range.

The range starts at the final mask define for `DCP3_CUR_STEREO_CONTROL`, then covers the end of the DCP3 block, full field metadata for several pipe-3 display blocks, and the beginning of the DCP4 block:

- Tail of `DCP3_CUR_STEREO_CONTROL`, then DCP3 LUT, CRC, DVMM PTE, flip/GSL/stereo, rotation, XDMA underflow, regamma, alpha, XDMA recovery, and surface counter fields.
- Full address-block sections for `LB3`, `DCFE3`, `DC_PERFMON6`, `DMIF_PG3`, `SCL3`, `BLND3`, `CRTC3`, and `FMT3`.
- Beginning of `DCP4`, from graphics enable/control/surface/prescale/input CSC/output CSC/common matrix A fields through the first two shift macros for `DCP4_COMM_MATRIXB_TRANS_C31_C32`.

The chunk has 2131 `#define` lines: 1066 `__SHIFT` macros and 1065 `_MASK` macros. The imbalance is caused by the requested boundaries: line 22354 is a mask whose shift appears in the previous chunk, while lines 24848-24849 are shifts whose masks appear in the next chunk.

## APIs And Data Surface

The API surface is entirely macro-based. Each register field is exposed as:

- `<REGISTER>__<FIELD>__SHIFT`: the bit offset used to position or extract the field.
- `<REGISTER>__<FIELD>_MASK`: the field mask within the register word, almost always with an `L` suffix.

These macros are intended to be paired with register address macros from `dce_12_0_offset.h`, for example `mmDCP3_DC_LUT_RW_MODE`, `mmCRTC3_CRTC_H_TOTAL`, `mmFMT3_FMT_CONTROL`, and `mmDCP4_GRPH_CONTROL`. Runtime code then uses helper macros such as `FD(reg__field)`, `get_reg_field_value()`, and `generic_reg_update_soc15()` to translate field names into masks and shifts.

Major field groups visible in this chunk:

- DCP3 display controller pipe fields: LUT programming (`DC_LUT_*`), PWL and 30-bit color data, LUT offsets, DCP CRC, DVMM PTE setup, flip-rate and GSL controls, stereo flip, hardware rotation, XDMA underflow diagnostics, regamma regions A/B, alpha, recovery surface, and surface counters.
- LB3 line-buffer fields: data format, memory control/status, desktop height, vline/vblank interrupts/status, black/keyer color fields, buffer urgency/status, MVP AFR flip FIFO/line insert, and MVP LB control.
- DCFE3 frontend fields: clock control, soft reset, memory power control/status, miscellaneous flags, and flush controls.
- DC_PERFMON6 fields: performance counter enables/selectors, counter state, perfmon control, threshold/mask state, and low/high counter values.
- DMIF_PG3 fields: pipe arbitration, watermark mask, urgency level, stutter and low-power controls, repeater programming, pre-processing control, and DVMM status.
- SCL3 scaler fields: coefficient RAM selection/data, mode, tap counts, bypass/replication, automatic mode, horizontal/vertical filter ratios and initial phases, update bits, sharpening, ALU control, conflict status, viewport, overscan, and mode-change detection/mask registers.
- BLND3 blender fields: blend control, SM control, secondary control, update lock/status, underflow interrupt, and register update status.
- CRTC3 timing generator fields: horizontal/vertical totals, blanking, sync A/B, triggers, force count, flow control, stereo, status/readback, update locking, VGA/test-pattern controls, MVP status, master enable/update, colors, vertical interrupts, CRC windows/data, external timing sync, static screen, 3D structure, GSL, range timing, and DRR control.
- FMT3 formatter fields: clamp components, dynamic expansion, format control, bit depth and dithering, random seeds, clamp control, CRC controls/signatures, side-by-side stereo, and 4:2:0 hblank early start.
- DCP4 initial graphics/color fields: graphics enable/control, LUT bypass and swap controls, primary/secondary surface addresses, pitch, offsets, start/end coordinates, input gamma, update/flip/interrupt status/control, DFQ status, compression metadata, outstanding request limit, prescale control/values, input CSC, output CSC, and common matrix A/B coefficients up to the partial `COMM_MATRIXB_TRANS_C31_C32` entry.

## Control Flow

There is no direct control flow in this chunk. It supplies constants for code that performs MMIO field operations elsewhere.

Visible consumer patterns in this repository are table-driven and macro-expanded:

- `dce120_resource.c` includes `dce_12_0_offset.h` and this header, then builds register tables using `SR()` and `SRI()` macros that combine base indexes with `mm...` register offsets.
- `dce120_timing_generator.c` includes this header and uses field names through `FD(reg__field)` in `CRTC_REG_UPDATE*`/`CRTC_REG_SET*` wrappers, plus `get_reg_field_value()` for status extraction.
- `dce120_hwseq.c`, `irq_service_dce120.c`, DCE 12 GPIO code, and `gmc_v9_0.c` include the same DCE 12 offset and shift/mask headers, so these definitions participate in display programming, interrupt handling, GPIO translation/factory setup, and some GMC diagnostics or setup paths.

All decisions about when to program a LUT, flip a surface, lock updates, enable interrupts, read CRCs, or adjust timing live in those consumers. This chunk only defines the bit encodings used by those operations.

## State And Invariants

The state represented here is immutable hardware register layout metadata encoded as preprocessor macros.

Important invariants visible in the range:

- Register field macros are organized in comment-delimited groups, with all shift defines for a register generally listed before all mask defines for that same register.
- Most fields are packed into 32-bit register masks. Full-register values use `0xFFFFFFFFL`; half-word coefficient/color fields commonly use `0x0000FFFFL` and `0xFFFF0000L`.
- Many paired coefficient or color registers use a repeated low/high pattern: field one at shift `0x0` with mask `0x0000FFFFL`, field two at shift `0x10` with mask `0xFFFF0000L`.
- DCP/LB/SCL/BLND/CRTC/FMT block numbers encode display-pipe instance identity. This chunk mostly describes pipe 3 and then starts pipe 4; consumers often calculate per-instance offsets from register address differences.
- Update-lock and pending bits appear across multiple blocks (`DCP3_*_UPDATE`, `SCL3_SCL_UPDATE`, `BLND3_BLND_UPDATE`, `CRTC3_CRTC_UPDATE_LOCK`, `DCP4_GRPH_UPDATE`), implying that consumers must preserve hardware update sequencing when touching related fields.
- Interrupt status/control registers often pair `*_OCCURRED` bits with `*_CLEAR`, `*_MASK`, `*_ACK`, or `*_MODE` fields; write-one-to-clear or mask semantics are determined by hardware and consumer code, not by this header.
- Several status registers expose readback or latch state, such as line-buffer vline/vblank status, DCFE memory power status, CRTC position/status/frame counts, FMT CRC signatures, and DCP surface/inuse status.

## Dependencies

Direct syntactic dependencies are minimal: this chunk only needs the C preprocessor. Semantic dependencies are broader:

- It depends on the opening header guard and earlier definitions in `dce_12_0_sh_mask.h`, outside this chunk.
- It is designed to be used with `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_offset.h`, which provides the matching `mm...` register addresses and base indexes.
- It depends on AMD's generated ASIC register source of truth for DCE 12; manual edits would need to stay consistent with the hardware programming guide or generator.
- Display code depends on exact macro spelling. Token-pasting helpers such as `FD(reg__field)` and register table macros fail at compile time if a field is renamed or if only a shift or mask half is available in the included header.
- Runtime correctness depends on common AMD register helpers interpreting `__SHIFT` and `_MASK` pairs consistently.

Observed include consumers for the DCE 12 shift/mask header include:

- `sources/linux/drivers/gpu/drm/amd/display/dc/dce120/dce120_timing_generator.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dce120/dce120_resource.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/hwss/dce120/dce120_hwseq.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dce120/irq_service_dce120.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dce120/hw_translate_dce120.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dce120/hw_factory_dce120.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/gmc_v9_0.c`

## Risks And Edge Cases

- Incorrect shift or mask constants would silently program the wrong hardware bits. In this area that could affect display timing, surface flips, line-buffer behavior, gamma/color conversion, CRC validation, interrupts, or power/stutter control.
- Partial register updates are especially risky for packed fields: a wrong mask can clear neighboring fields when helpers perform read-modify-write operations.
- Update-lock and pending-state fields are timing-sensitive. Misusing `*_UPDATE_LOCK`, `*_UPDATE_PENDING`, `*_SURFACE_UPDATE_*`, or CRTC master update fields can cause visible display corruption or missed flips.
- Interrupt definitions require correct clear/mask/ack handling. Treating a status bit as a normal writable field can either fail to clear an interrupt or accidentally mask future events.
- CRC and readback fields are diagnostic/status surfaces; stale or misread masks can produce false validation failures in display tests.
- The line-buffer, DMIF, DVMM, urgency, and stutter fields influence memory fetch behavior. Incorrect values can manifest as underflow, stutter, or power-management regressions rather than immediate compile failures.
- DCP3 and DCP4 use repeated names with only the block index changed. Copy/paste or generator errors can compile cleanly but bind consumers to the wrong pipe instance.
- The range boundary is not aligned to register groups. Any per-chunk analysis that assumes complete shift/mask pairs inside this chunk would be wrong for `DCP3_CUR_STEREO_CONTROL` and `DCP4_COMM_MATRIXB_TRANS_C31_C32`.

## Unresolved Cross-Chunk References

- The first line, `DCP3_CUR_STEREO_CONTROL__CURSOR_SECONDARY_OFFSET_MASK`, belongs to a register group whose comment and shift definitions are in the previous chunk.
- Earlier DCP3 cursor, surface, graphics, and base DCP setup fields are outside this range, so the full DCP3 pipe state cannot be reconstructed from this chunk alone.
- The chunk ends after `DCP4_COMM_MATRIXB_TRANS_C31_C32__COMM_MATRIXB_TRANS_C31__SHIFT` and `...C32__SHIFT`; the matching masks for that register and later DCP4 fields begin in the next chunk.
- DCP0-DCP2, LB0-LB2, SCL0-SCL2, BLND0-BLND2, CRTC0-CRTC2, and FMT0-FMT2 definitions are outside this range. Consumers may rely on symmetry across those instances.
- Matching register address macros are in `dce_12_0_offset.h`, not in this chunk. This chunk cannot by itself identify MMIO addresses or base-index segments.
- Hardware semantics for each field, including legal enum values and write-clear behavior, are not encoded here and must be resolved from AMD hardware documentation or runtime consumers.
