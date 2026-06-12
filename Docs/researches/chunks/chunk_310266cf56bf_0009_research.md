# Chunk Research: chunk_310266cf56bf_0009

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_sh_mask.h`
Line range: 19858-22353

## Scope

This chunk is a slice of the generated DCE 12.0 register shift/mask header. It contains only comments and preprocessor constants; there are no functions, types, storage definitions, or executable statements.

The visible range contributes 2,132 `#define` macros: 1,066 `__SHIFT` constants and 1,066 matching `_MASK` constants. These encode bit positions and bit masks for display engine registers. The chunk begins with the final mask macro for `DCP2_REGAMMA_CNTLA_END_CNTL1` and ends before the final mask macro for `DCP3_CUR_STEREO_CONTROL`, so both boundaries are partial register blocks.

## APIs And Data Defined

The exported API surface is a generated macro catalog. Each register field is represented by a pair of constants:

- `<REGISTER>__<FIELD>__SHIFT`: the bit offset used when packing or extracting a field.
- `<REGISTER>__<FIELD>_MASK`: the register mask for that field, usually a 32-bit hex literal with an `L` suffix.

Major register groups visible in this chunk:

- `DCP2_*`: regamma control A/B endpoint and region fields, alpha control, XDMA recovery and underflow/flip diagnostics, and graphics surface counters.
- `LB2_*`: line buffer data format, memory control/status, vertical line and blank interrupt/status bits, keyer colors, buffer urgency/status, no-outstanding-request status, and MVP flip controls.
- `DCFE2_*`: display front-end clock, soft reset, memory power control/status, misc, and flush fields.
- `DC_PERFMON5_*`: performance counter control, state, counter selection, value interrupt status/ack/mask, and counter value words.
- `DMIF_PG2_*`: display memory interface pipe arbitration, watermark masking, urgency levels, stutter/low-power controls, repeater programming, preprocessing, and DVMM status.
- `SCL2_*`: scaler coefficient RAM access, mode/tap/filter controls, viewport and overscan sizing, mode-change detection, update, sharpening, ALU, and coefficient conflict status.
- `BLND2_*`: blender control, stereo/multiplane control, update status/locking, and underflow interrupt fields.
- `CRTC2_*`: timing generator horizontal/vertical totals, syncs, triggers, counting, stereo, snapshot, interrupts, update locks, test pattern, master enable/update, colors, CRC, external timing sync, static screen, 3D structure, global swap lock, range timing, and dynamic refresh-rate controls.
- `FMT2_*`: formatter clamp, dynamic expansion, output format control, bit-depth truncation/dither/FRC, CRC masks/signatures, side-by-side stereo, and 4:2:0 hblank early start.
- `DCP3_*`: the start of the DCP3 plane block, including graphics enable/control/swap/surfaces/updates/flip/interrupts/compression, prescale, input/output CSC matrices, common matrices, denorm/round/clamp/keying, degamma/gamut remap, spatial dither, random seeds, cursor address/size/position/colors/update, request filtering, and the first part of cursor stereo control.

The chunk also contains address-block markers for `dce_dc_lb2_dispdec`, `dce_dc_dcfe2_dispdec`, `dce_dc_dc_perfmon5_dispdec`, `dce_dc_dmif_pg2_dispdec`, `dce_dc_scl2_dispdec`, `dce_dc_blnd2_dispdec`, `dce_dc_crtc2_dispdec`, `dce_dc_fmt2_dispdec`, and `dce_dc_dcp3_dispdec`.

## Control Flow

There is no local control flow. Runtime control flow appears only in code that includes this header and uses the macros to compose MMIO register values or decode MMIO register values.

Typical downstream use is expected to combine these field constants with register addresses from `dce_12_0_offset.h`, then read/write hardware registers through AMDGPU/DC register helpers. The consuming control flow lives in DCE 12.0 display code such as timing generator setup, interrupt service setup, hardware sequencing, GPIO translation/factory code, and resource construction. This chunk itself only supplies the bit layout constants those paths depend on.

## State And Data Effects

The macros define compile-time constants and do not allocate memory or mutate software state. Their practical state effect is indirect: any code that writes registers using these masks can alter display hardware state.

Important hardware state represented here includes:

- Plane 2 and plane 3 display pipeline state: regamma, graphics surface addresses, format, scaling, blending, CSC, cursor, and compression controls.
- Timing-generator state for CRTC2: totals, blanking, sync, interrupts, stereo, snapshots, CRCs, dynamic refresh, and master/update locks.
- Memory and buffering state: line buffer status/urgency, DCFE memory power, DMIF arbitration/stutter/low-power behavior, and DCP/DCP3 outstanding requests.
- Diagnostics and interrupts: underflow, vline/vblank, CRTC vertical/update/range timing, external sync, formatter CRC, performance counters, and blender underflow.

Correctness depends on each `__SHIFT` and `_MASK` pair matching the actual DCE 12.0 hardware register specification.

## Dependencies

- This file is protected by the `_dce_12_0_SH_MASK_HEADER` include guard, declared earlier in the same header.
- The macros are coupled to `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_offset.h`, which supplies matching `mm...` register offsets and `_BASE_IDX` constants. For example, `mmDCP2_REGAMMA_CNTLA_END_CNTL1`, `mmFMT2_FMT_BIT_DEPTH_CONTROL`, and `mmDCP3_CUR_STEREO_CONTROL` are defined there.
- DCE 12.0 AMDGPU/DC files include both the offset and sh/mask headers, including `amdgpu/gmc_v9_0.c`, `display/dc/dce120/dce120_timing_generator.c`, `display/dc/irq/dce120/irq_service_dce120.c`, `display/dc/hwss/dce120/dce120_hwseq.c`, `display/dc/gpio/dce120/*`, and `display/dc/resource/dce120/dce120_resource.c`.
- The naming convention matches other generated ASIC register headers under `include/asic_reg/dce/` and `include/asic_reg/dcn/`, so shared helper macros may construct field names through register/field macro lists rather than spelling every macro directly.

## Risks And Invariants

- The requested range is not a syntactic unit. Line 19858 is only the `_MASK` half of `DCP2_REGAMMA_CNTLA_END_CNTL1`; its comment and `__SHIFT` half are on lines 19856-19857. Line 22353 omits `DCP3_CUR_STEREO_CONTROL__CURSOR_SECONDARY_OFFSET_MASK`, which is on line 22354.
- Shift/mask pair consistency is the core invariant. A field's mask must match its shift and width; a mismatch would silently corrupt MMIO packing/extraction.
- Register-block numbering matters. Many names are instance-specific (`DCP2`, `LB2`, `CRTC2`, `FMT2`, `DCP3`). Accidentally copying a mask between instances or ASIC generations could program the wrong plane/timing-generator block.
- These values are hardware-facing. Incorrect masks for control, update-lock, interrupt-ack, reset, memory-power, or surface-address fields can cause display corruption, missed interrupts, stuck updates, underflow, or writes to the wrong register bits.
- Several masks cover status and acknowledgement bits in the same register families. Consumers must preserve write-one-to-clear or ack semantics where applicable; the header does not encode access type.
- The constants look generated. Manual edits are high risk unless regenerated from the authoritative register database and checked against the matching offset/default headers.

## Unresolved Cross-Chunk References

- The start of `DCP2_REGAMMA_CNTLA_END_CNTL1` is immediately before this chunk, so the complete register block requires the previous chunk.
- `DCP3_CUR_STEREO_CONTROL__CURSOR_SECONDARY_OFFSET_MASK` is immediately after this chunk, and the later DCP3 LUT/regamma blocks continue beyond the range.
- The complete file-level include guard, copyright, earlier DCE/DCP/LB/CRTC blocks, and final `#endif` are outside this chunk.
- The authoritative register generator or hardware database that produced these masks is not visible here.
- Consumer code that maps these macros into concrete register reads/writes is outside the requested line range; full behavioral validation requires those chunks plus `dce_12_0_offset.h`.
