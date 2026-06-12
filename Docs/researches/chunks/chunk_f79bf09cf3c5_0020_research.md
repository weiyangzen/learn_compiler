# Chunk Research: chunk_f79bf09cf3c5_0020

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_sh_mask.h`
Line range: 47170-49549

## Scope

This chunk is a generated bitfield shift/mask slice from the DCN 3.1.5 register header. It contains `#define` constants for field positions (`__SHIFT`) and masks (`_MASK`) used by AMD display code to update DCN HPO DisplayPort stream/audio/metadata registers.

The range is preprocessor data only. It contains no functions, structs, enums, executable statements, or local control flow. It starts with the trailing `APG0_APG_SPARE__APG_SPARE_MASK` from the previous address block, then covers DME6/VPG6 and `DP_SYM32_ENC0` tail blocks, complete repeated blocks for stream encoder/APG/DME/VPG/DP SYM32 instances 1 and 2, and ends inside the `DP_SYM32_ENC2` address block after `DP_SYM32_ENC2_DP_SYM32_ENC_VID_VBID_CONTROL`.

Visible address blocks:

- `dce_dc_hpo_dp_stream_enc0_dme_dme_dispdec`
- `dce_dc_hpo_dp_stream_enc0_vpg_vpg_dispdec`
- `dce_dc_hpo_dp_sym32_enc0_dispdec`
- `dce_dc_hpo_dp_stream_enc1_dispdec`
- `dce_dc_hpo_dp_stream_enc1_apg_apg_dispdec`
- `dce_dc_hpo_dp_stream_enc1_dme_dme_dispdec`
- `dce_dc_hpo_dp_stream_enc1_vpg_vpg_dispdec`
- `dce_dc_hpo_dp_sym32_enc1_dispdec`
- `dce_dc_hpo_dp_stream_enc2_dispdec`
- `dce_dc_hpo_dp_stream_enc2_apg_apg_dispdec`
- `dce_dc_hpo_dp_stream_enc2_dme_dme_dispdec`
- `dce_dc_hpo_dp_stream_enc2_vpg_vpg_dispdec`
- `dce_dc_hpo_dp_sym32_enc2_dispdec`

## APIs And Data Defined

- Public API surface is generated C macro names of the form `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- The chunk contains 2,147 visible `#define` lines: 1,073 shift macros and 1,074 mask macros. The extra mask is the chunk-opening `APG0_APG_SPARE__APG_SPARE_MASK`, whose matching shift macro is in the previous chunk.
- `DME6`, `DME7`, and `DME8` define metadata engine controls: HUBP requestor ID, engine enable, stream type, double-buffer pending/taken/clear/disable state, missed-transmission status/clear, and DME memory power force/disable/state/default low-power fields.
- `VPG6`, `VPG7`, and `VPG8` define generic secondary data packet access/data, generic packet frame-update and immediate-update control for packet slots 0-14, generic status/clear fields, memory power state, ISRC access/data bytes, and MPEG info fields.
- `DP_STREAM_ENC1` and `DP_STREAM_ENC2` define stream encoder clock enables/status sources, pixel/audio input mux selection, clock-ramp FIFO controls, FIFO counters/status, and spare register masks.
- `APG1` and `APG2` define audio packet generator control, sample layout/channel controls, debug generation controls, packet controls, audio CRC controls/results/status, memory power controls, and spare masks.
- `DP_SYM32_ENC0`, `DP_SYM32_ENC1`, and `DP_SYM32_ENC2` define 32-bit-symbol DP encoder field masks for encoder enable/status, FIFO control, MSA double-buffering, pixel format programming, MSA payload words, HBLANK, SDP/GSP packet control slots 0-14, SDP stream/audio/metadata controls, MSA/VBID controls, video stream enable/status, panel replay tunneling optimization, CRC controls/results/status, memory power controls, and spare registers. In this requested range, instance 2 is only visible through `VID_VBID_CONTROL`; its subsequent video stream/CRC/memory-power/spare fields continue after the chunk.

## Control Flow

There is no runtime control flow in this chunk. These macros are compile-time constants consumed by register access helpers and register-table initializers elsewhere in the AMD display driver.

The implied consuming flow is:

1. A DCN 3.1.5 display source includes this `*_sh_mask.h` header together with the matching offset header.
2. Register programming macros token-paste a register and field name to retrieve the shift and mask constants.
3. Read/modify/write helpers clear the field with the mask, shift the new value by `__SHIFT`, and write the resulting register value through MMIO.
4. Hardware state changes in HPO DP stream encoders, audio packet generators, metadata engines, video packet generators, or SYM32 encoders.

The repeated instance layout is important to consumers: stream/APG/DME/VPG/SYM32 instance numbers must remain aligned, for example `DP_STREAM_ENC2`, `APG2`, `DME8`, `VPG8`, and `DP_SYM32_ENC2` all describe parts of the same visible HPO DP stream encoder generation pattern.

## State And Data Effects

- The chunk itself has no mutable state and performs no direct reads or writes.
- Consumers use these constants to program hardware state in DP stream clocks, muxes, FIFOs, audio packet generation, metadata packet transfer, generic SDP packet scheduling, video stream enablement, panel replay tunneling optimization, CRC collection, and SRAM/memory low-power controls.
- Several fields expose status or pending bits, such as metadata double-buffer pending/taken, generic packet update pending, stream/FIFO status, CRC valid, audio mute status, and memory power state. These are read by consumers but not mutated by this header.
- Several fields are clear-on-write style controls by naming convention, including `METADATA_DB_TAKEN_CLR`, `METADATA_TRANSMISSION_MISSED_CLR`, `VPG_GENERIC_CONFLICT_CLR`, and APG CRC clear controls. A wrong mask or shift can clear the wrong status bit.
- Many packet-control fields are repeated over generic slots 0-14. The same bit layout is copied across all slots: continuous video/idle transmission enables, one-shot trigger and position, double-buffer enable/pending, payload size, SOF reference, missed-deadline/pending status, and transmission line number.
- Full-width spare/data masks such as `0xFFFFFFFFL` intentionally expose the whole 32-bit register payload.

## Dependencies

- The matching offset header for register addresses is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_offset.h`; this chunk only provides field layout, not register offsets.
- Consumers depend on AMD display register helper macros that combine offsets with masks/shifts, commonly through `REG_GET`, `REG_SET`, `REG_UPDATE`, `REG_UPDATE_2`, field-list macros, and generated register tables.
- HPO DP encoder implementation files under AMD display code are the likely primary consumers for `DP_STREAM_ENC*`, `APG*`, `DME*`, `VPG*`, and `DP_SYM32_ENC*` fields.
- The surrounding generated header provides the include guard, earlier instance-0 fields, later instance-2 tail fields, later HPO DP stream instances, and the closing `#endif`.
- Correct semantics ultimately depend on the ASIC register database used to generate this header; this chunk does not document reset values, access type, or side effects beyond field names and bit positions.

## Risks And Invariants

- Numeric fidelity is the central invariant. Changing a shift or mask can silently make a register update touch the wrong bits while still compiling cleanly.
- Shift/mask pairs must remain synchronized. The field named before `__SHIFT` must have the same base register and field name as the corresponding `_MASK` macro.
- The chunk starts with a boundary artifact: `APG0_APG_SPARE__APG_SPARE_MASK` appears without the matching `APG0_APG_SPARE__APG_SPARE__SHIFT` in this range.
- The chunk ends before the remainder of the `DP_SYM32_ENC2` register set, so instance-2 completeness cannot be judged from this chunk alone.
- Repeated instance blocks invite copy/paste or generator drift. Fields for `VPG6/7/8`, `DME6/7/8`, `APG1/2`, and `DP_SYM32_ENC0/1/2` should preserve identical layouts where the hardware blocks are repeated.
- Many fields are status, pending, or clear bits. Treating those as normal configuration bits in consuming code can cause missed packet updates, stale metadata state, or unintended status clearing.
- GSP generic packet slots 0-14 have dense one-bit masks and pending masks. Off-by-one slot numbering would schedule or inspect the wrong SDP packet.
- Line-number fields use upper-half masks such as `0xFFFF0000L`; consumers must preserve the lower control bits when updating line numbers.
- Memory power fields expose force/disable/state/default-low-power controls. Incorrect masks here can affect power gating and block availability.

## Unresolved Cross-Chunk References

- The matching shift for the opening `APG0_APG_SPARE__APG_SPARE_MASK` is in the previous chunk.
- The earlier portions of stream encoder 0 and APG0 are outside this range, so instance-0 stream/APG coverage is only partial here.
- The `DP_SYM32_ENC2` block continues after line 49549 with `VID_STREAM_CONTROL`, panel replay, CRC, memory power, and spare registers.
- Later stream encoder instances, beginning with `dce_dc_hpo_dp_stream_enc3_dispdec`, start immediately after this chunk and are needed to verify the full repeated HPO DP pattern.
- Actual register offsets, base indices, register access wrappers, and call sites that program these fields are outside this chunk.
