# Chunk Research: chunk_f3221e725403_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_sh_mask.h`  
Line range: 7206-9818

## Scope

This chunk covers 2,613 lines from the generated AMD DCN 3.0.2 register shift/mask header. It contains C preprocessor constants only: no functions, structs, executable statements, includes, or conditional compilation in this range.

The range starts inside the `AZALIA_AUDIO_DTO` register definition: line 7206 contains `AZALIA_AUDIO_DTO__AZALIA_AUDIO_DTO_MODULE__SHIFT`, while the paired phase shift and register comment are just before the chunk. It ends inside `HUBP1_DCSURF_ADDR_CONFIG`: line 9818 contains only the `NUM_PIPES_MASK`, with the remaining masks for `PIPE_INTERLEAVE`, `MAX_COMPRESSED_FRAGS`, and `NUM_PKRS` after the chunk.

The visible chunk contains 2,066 `#define` lines, mostly paired `__SHIFT` and `_MASK` macros.

## APIs And Data Surface

The API exposed by this chunk is a compile-time macro namespace used by AMDGPU display code to encode and decode memory-mapped register bitfields. Macro names follow the generated pattern:

- `<REGISTER>__<FIELD>__SHIFT` for the bit offset.
- `<REGISTER>__<FIELD>_MASK` for the bit mask.

Major register/address-block groups visible here:

- Azalia/HDA audio controller fields: DTO setup, SOCCLK control, underflow filler sample, DMA snoop/isochronous controls, cyclic buffer sync, global/output/input payload capabilities, CRC control/result registers, and memory power control/status.
- Azalia F0 codec root and stream/endpoint index-data windows: root parameters, function controls, audio port connectivity, GTC group offsets, `AZF0STREAM8` through `AZF0STREAM15`, and `AZF0INPUTENDPOINT0` through `AZF0INPUTENDPOINT7`.
- DCHUBBUB SDPIF and return path: SDPIF configuration/security levels, VM framebuffer/AGP/local HBM aperture registers, memory power state fields, return-path DCC configuration slots, CRC controls/results, and IO status fields.
- DCHUBBUB arbitration and timing: outstanding request limits, saturation/QOS forcing, DRAM state control, watermark sets A-D, global timer, surface check addresses, VTG controls, soft reset, clock control, DCFCLK control, performance measurement, timeout detection/interrupt status, fractional urgent bandwidth, and FMON controls.
- DC performance monitor 5 and 6 register fields: perfcounter control, counted-value type, per-counter state selection, perfmon state/report count, counter-off interrupt controls, interrupt status/ack bits, and high/low counter-value readback selectors.
- DCHUBBUB VM request interface: VM context 0-15 control and page-table base/start/end high/low registers, default address registers, fault control/status, and fault address.
- HUBP0/HUBPREQ0/HUBPRET0/CURSOR0_0 fields: surface format/tiling/viewports, request sizing, HUBP clock/power/measurement controls, surface pitch and addresses, flip controls and interrupts, surface-in-use tracking, TTU/QOS/preload timing, VM/TLB controls, prefetch/vblank/flip/nominal timing parameters, memory power status, return-line control/status, cursor position/size/hotspot/stereo/memory power, and DM data transport/QOS/status/software data fields.
- The start of HUBP1 surface configuration and address configuration fields.

Representative stateful hardware controls in this macro surface include interrupt `STATUS`/`ACK` fields, reset bits, clock enable/disable fields, memory power force/disallow bits, VM fault fields, surface flip pending/status bits, underflow indicators, CRC completion bits, and performance-counter active/status bits.

## Control Flow

There is no runtime control flow in the chunk. The only ordering is generated declaration order grouped by address-block comments. Runtime control flow is external: display driver code includes this header, then uses these constants with register read/modify/write helpers to construct masks, shift values, poll status bits, acknowledge interrupts, or program hardware registers.

The visible declaration sequence moves from the tail of the HDA Azalia controller block into Azalia codec root/stream/input-endpoint windows, then into DCHUBBUB SDPIF/return/arbitration/VM/perfmon blocks, then HUBP0 request/return/cursor blocks, and finally begins HUBP1.

## State And Ownership

This header owns no mutable state. The macros describe hardware register layout for DCN 3.0.2 ASIC blocks. The hardware state they name is owned by the GPU display engine and accessed elsewhere through AMDGPU/DC register access abstractions.

Important state categories represented by bitfields in this chunk:

- Audio engine state: Azalia DTO phase/module, DMA snoop and isochronous settings, payload capabilities, cyclic-buffer position/sync, stream/endpoint indirect index-data registers, CRC status/results, and audio memory power state.
- Memory and VM state: framebuffer/AGP/local HBM windows, VM context page-table addresses, VM default address, fault control/status/address, system aperture limits, and L1 TLB controls.
- Display hub arbitration state: QOS force fields, outstanding request limits, urgent bandwidth fractions, DRAM clock/self-refresh watermarks, timeout detection, performance measurement, and FMON state.
- Plane-fetch state for HUBP0/HUBPREQ0: surface formats, tiling, viewports, surface addresses and metadata addresses, flip sequencing, TTU/QOS deadlines, prefetch/vblank/flip timing parameters, and in-use/earliest-in-use address tracking.
- Cursor and DM data state: cursor enable/mode/format, address, size, position, hotspot, stereo selection, memory power, DM data address/size/repeat/update flags, QOS level, done/underflow status, and software payload data.

## Dependencies

The chunk depends on the generated register-header ecosystem under `drivers/gpu/drm/amd/include/asic_reg/dcn/`. It is meaningful only when paired with matching address-definition headers and driver code that knows the register names, address blocks, and hardware programming sequence.

Likely direct consumers include AMDGPU display core code using macros such as `REG_SET`, `REG_UPDATE`, `REG_GET`, field list initializers, or generated register tables. This chunk itself does not include those helpers, but its naming convention is designed for them.

Cross-file dependencies include:

- Register address headers that define the base register names corresponding to these `_SH_MASK` constants.
- DCN 3.0.2-specific resource, hubbub, hubp, cursor, VM, audio, and performance-monitor code that programs these fields.
- Hardware documentation or generator inputs that define the authoritative bit positions and masks.

## Risks And Edge Cases

- The chunk begins and ends on partial register definitions. A per-file merge must combine adjacent chunks before assessing completeness of `AZALIA_AUDIO_DTO` and `HUBP1_DCSURF_ADDR_CONFIG`.
- These constants are generated hardware ABI. Renaming a macro or changing a mask/shift value can silently break register programming even though the C compiler only sees integer constants.
- Many fields are write-one-to-clear or status/ack style, especially interrupt and underflow/fault fields. Incorrect external use can clear diagnostics or leave interrupts asserted.
- Paired high/low address fields, page-table start/end fields, and surface/meta-surface address pairs must be programmed consistently by consumers; this header cannot enforce ordering or atomicity.
- Several families repeat with numeric suffixes, such as VM contexts 0-15, streams 8-15, endpoints 0-7, surfaces/cursors, and watermark sets A-D. Copy/paste mistakes between instances are easy and may compile cleanly.
- Masks with wide values such as `0xFFFFFFFFL` and high-bit masks depend on unsigned-style handling in consuming code. Signed intermediate arithmetic or wrong register width assumptions would be risky.
- The file uses `L` suffixed constants. On Linux targets this is conventional for register headers, but external tooling that assumes plain 32-bit literals may need to normalize them.

## Unresolved Cross-Chunk References

- The `AZALIA_AUDIO_DTO` comment and `AZALIA_AUDIO_DTO_PHASE__SHIFT` macro are before line 7206; this chunk only contains the module shift and both masks.
- The enclosing `dce_dc_hda_azf0controller_dispdec` address-block comment starts before this range, so the first visible Azalia controller macros require previous-chunk context.
- The remaining `HUBP1_DCSURF_ADDR_CONFIG` masks and subsequent HUBP1 tiling/viewport/request fields are after line 9818.
- The actual register addresses, helper macros, and driver call sites are outside this chunk, so this report cannot prove which fields are actively used versus carried as generated definitions.
- The generator source or hardware XML/register database is not visible in this chunk; any discrepancy between mask and shift values must be checked against those upstream inputs or adjacent generated headers.
