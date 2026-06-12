# Chunk Research: chunk_f89d44d430e5_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_0_sh_mask.h`
Line range: 4133-7722

## Scope And Role

This chunk is a generated register bitfield mask/shift section for AMD DCE 11.0 display hardware. It contains 3,590 preprocessor definitions arranged as 1,795 `_MASK` and `__SHIFT` pairs. The definitions name bit positions inside memory-mapped display controller registers; this file does not define register addresses, functions, structs, enums, or executable logic.

The slice starts inside the `DC_GPIO_PWRSEQ_Y` register definition, then covers GPIO pad controls, AUX/I2C pad controls, large reserved macro-control windows, graphics plane and cursor fields, color/gamma/LUT fields, digital encoder/HDMI/audio packet fields, TMDS fields, and a large DMCU interrupt/performance-monitor area. It ends inside `DMCU_PERFMON_INTERRUPT_TO_UC_EN_MASK3`.

## APIs And Entry Points

The only API surface in this chunk is the C preprocessor macro namespace exported by the header:

- Each field provides a `<REGISTER>__<FIELD>_MASK` macro and a matching `<REGISTER>__<FIELD>__SHIFT` macro.
- Consumers combine these with register address definitions from companion ASIC register headers and driver helpers that pack, mask, shift, read, and write MMIO register fields.
- Visible register families include `DC_GPIO_*`, `PHY_AUX_CNTL`, `DVO_*`, `DAC_MACRO_CNTL_RESERVED*`, `UNIPHY_MACRO_CNTL_RESERVED*`, `DCRX_PHY_MACRO_CNTL_RESERVED*`, `DPHY_MACRO_CNTL_RESERVED*`, `GRPH_*`, `INPUT_*`, `OUTPUT_*`, `COMM_MATRIX*`, `DC_LUT_*`, `REGAMMA_*`, `DIG_*`, `HDMI_*`, `AFMT_*`, `TMDS_*`, and `DMCU_*`.

There are no callable entry points. Inclusion of the header makes the macros available to AMDGPU display code compiled for DCE 11.0.

## Control Flow

There is no runtime control flow in this chunk. The preprocessor performs simple textual substitution when other C files reference these macros.

The apparent organization is declarative and sequential:

- Lines 4133-4218 finish GPIO power-sequence output fields and define pad strength, AUX, and I2C pad masks.
- Lines 4219-5186 cover DVO controls and many full-width reserved macro-control registers for DAC, UNIPHY, DCRX PHY, and DPHY blocks.
- Lines 5187-5932 define DCP/graphics-plane, surface address, update, flip, CSC, gamma, gamut, dither, cursor, LUT, CRC, virtual-memory, and underflow fields.
- Lines 5933-6638 define DIG, HDMI, AFMT, audio infoframe, generic packet, ACR, TMDS, and digital encoder debug/test fields.
- Lines 6639-7722 define DMCU control/status, firmware address/checksum fields, RAM access, event triggers, microcontroller interrupts, host/uC interrupt masks, scratch/communication registers, and DMCU performance-monitor interrupt status/uC-enable masks.

## State And Invariants

The state represented here is hardware register state, not software-owned mutable state:

- GPIO and pad state includes power-sequence input bits, drive-strength fields, AUX/DDC pad wake/pull-down/enable controls, I2C SCL/SDA masks, output enables, and sampled line values.
- Reserved macro-control ranges are exposed as full 32-bit fields with mask `0xffffffff` and shift `0x0`, preserving raw access to undocumented or reserved register slots.
- Graphics-plane state covers enable, format/depth, tiling, swap, surface addresses and high dword addresses, pitch, viewport start/end, update locks/pending bits, flip control, request limits, XDMA recovery/underflow state, and stereo sync.
- Color pipeline state covers input/output CSC matrices, common transform matrices, denormalization, rounding, clamps, color key ranges, degamma/gamut remap controls, spatial dithering, LUT read/write/autofill controls, CRC masks/results, and regamma regions.
- Cursor state covers mode, expansion, address, size, position, hot spot, color registers, update pending/taken bits, request filtering, and stereo cursor controls.
- Digital output state covers DIG frontend/backend control, CRC and test patterns, FIFO status, display-clock switch status, HDMI packet controls, audio/AFMT infoframes, generic packet payloads, ACR timing/status, IEC 60958 channel-status fields, TMDS control symbols, DC balancer, lane enable, and debug registers.
- DMCU state covers microcontroller reset/enable/security/interrupt behavior, firmware address ranges/checksum fields, ERAM/IRAM access, event triggers, internal interrupt status, spread-spectrum interrupt state, host/uC interrupt masks, communication mailbox registers, test debug access, and performance-monitor interrupt status/routing.

Important macro invariants visible in this range:

- Every field has a mask/shift pair, and the counts are balanced in this chunk.
- Single-bit fields use masks such as `0x1`, `0x2`, or higher single-bit values with matching shift values.
- Packed repeated fields, especially performance-monitor counters, map sequential counter numbers to sequential bit positions.
- Several interrupt status registers define both `_INT_OCCURRED` and `_INT_CLEAR` names with identical masks and shifts, reflecting read-vs-write semantics on the same bit position.
- Full-register raw fields consistently use mask `0xffffffff` and shift `0x0`.

## Dependencies

This chunk depends on context outside the visible lines for meaning and safe use:

- The file-level include guard and license header are before the chunk.
- Register address macros are not in this chunk; these `_SH_MASK` macros must be paired with address definitions, normally from the matching DCE 11.0 register definition headers.
- AMDGPU/DCE code must know each register's access type and side effects. The mask names alone do not encode whether a bit is read-only, write-one-to-clear, latched, volatile, or reserved.
- The generated naming convention is a dependency: driver register helper macros typically construct field operations from `<REGISTER>`, `<FIELD>_MASK`, and `<FIELD>__SHIFT` names.
- Hardware documentation supplies semantic details for values wider than one bit, such as pixel formats, surface modes, color matrix coefficient formats, HDMI/AFMT packet options, TMDS encodings, and DMCU interrupt routing.

## Risks And Edge Cases

- Because this is hardware-facing generated data, a wrong numeric mask or shift can silently program the wrong bitfield and cause display bring-up, audio, link-training, interrupt, or power-management failures.
- The chunk includes many reserved or full-width raw fields. Writing those values without ASIC-specific guidance can alter undocumented hardware state.
- Interrupt fields with shared `_INT_OCCURRED` and `_INT_CLEAR` bit positions are risky for generic read-modify-write code; clearing may require writing a bit that also reads as status.
- DMCU interrupt and performance-monitor masks are dense and repetitive. Copy/paste or generator errors are difficult to detect by inspection, especially across repeated DCI, DCO, DCCG, DCFE, HUBP, WB, and DCRX counter groups.
- The source range starts and ends in the middle of logical register groups, so local completeness checks should not assume `DC_GPIO_PWRSEQ_Y` or `DMCU_PERFMON_INTERRUPT_TO_UC_EN_MASK3` are fully represented here.
- The header does not encode register ordering, reset values, access width, locking requirements, power-domain requirements, or sequencing constraints.

## Unresolved Cross-Chunk References

- Lines immediately before 4133 define earlier `DC_GPIO_PWRSEQ_Y` fields and related `DC_GPIO_PWRSEQ_EN` macros; this chunk only contains the `VSYNC_IN` and `HSYNC_IN` tail for that register.
- Lines after 7722 continue `DMCU_PERFMON_INTERRUPT_TO_UC_EN_MASK3` with `DCFE5` performance-monitor counter routing and likely additional off/remaining interrupt-enable fields.
- The companion address header defining the actual MMIO offsets for these register names is outside this source range.
- Consumer code that uses these masks and shifts is outside this file, so this chunk alone cannot identify which fields are actively used by the driver versus generated but unused.
- Hardware semantics for reserved registers and multi-bit encoded values are not visible in this generated mask header.
