# Chunk Research: chunk_aeae38e8362c_0018

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_sh_mask.h`
Line range: 42139-44609

## Scope

This chunk is a middle slice of the generated DCE 12.0 register shift/mask header. It contains only C preprocessor constants; there are no functions, structs, branches, loops, or direct MMIO reads/writes in the requested range.

The visible range covers the tail of the `DIG4` display encoder mask set, all visible `DP4`, `DIG5`, and `DP5` mask sets, and the opening part of `DIG6` through the first mask in `DIG6_TMDS_CTL_BITS`. It starts just after the `//DIG4_HDMI_ACR_48_0` register comment and ends before the remaining `DIG6_TMDS_CTL_BITS` masks.

## APIs And Data Defined

- Public API is entirely macro based. Each field is exposed as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- This chunk contains 2,155 `#define` entries: 1,079 `__SHIFT` macros and 1,076 `_MASK` macros. The three-macro imbalance comes from the ending boundary: `DIG6_TMDS_CTL_BITS` has four visible shifts but only `TMDS_CTL0_MASK` before line 44609.
- Register-comment grouping shows 304 register blocks plus 4 address-block markers.
- Prefix coverage by generated display instance:
  - `DIG4`: 260 macros for late HDMI ACR/status, AFMT audio/infoframe, DIG back-end, TMDS, lane enable, and AFMT control fields.
  - `DP4`: 342 macros for DisplayPort link, pixel format, MSA, video timing, DPHY/link training, CRC, secondary-data packets, audio timing, and MST/MSE allocation/status fields.
  - `DIG5`: 648 macros for a full digital encoder/audio formatter/HDMI/TMDS block.
  - `DP5`: 342 macros mirroring the `DP4` DisplayPort block for instance 5.
  - `DIG6`: 563 visible macros for the start of a full digital encoder block, ending mid-`DIG6_TMDS_CTL_BITS`.

Major register families in this chunk include HDMI control/status/audio clock regeneration/generic packet controls, AFMT AVI/MPEG/audio/generic/ISRC infoframes, IEC 60958 channel-status fields, audio CRC/test ramp controls, DIG front/back-end controls, TMDS control characters/patterns/DC balancer generation controls, DP link/video/MSA/PHY training and CRC controls, DP secondary packet controls, and DP MST MSE rate/SAT controls.

## Control Flow

There is no runtime control flow inside the chunk. Runtime behavior is introduced by consumers that include this header together with `dce_12_0_offset.h`.

Typical control flow is:

1. A DCE120 source file includes `dce_12_0_offset.h` and this shift/mask header.
2. Register-list macros construct per-block register address, shift, and mask tables or pass field pairs directly through helper macros.
3. Access helpers such as `FD(reg__field)`, `generic_reg_update_soc15`, `dm_read_reg_soc15`, `get_reg_field_value`, and `set_reg_field_value` combine the generated `__SHIFT` and `_MASK` constants with register addresses.
4. Display code performs read/modify/write, polling, or field extraction against actual MMIO registers.

Visible DCE120 include consumers include `dce120_timing_generator.c`, `dce120_resource.c`, `irq_service_dce120.c`, `dce120_hwseq.c`, GPIO factory/translate code, and `gmc_v9_0.c`. Stream-encoder register lists in `dce_stream_encoder.h` reference many same-field families visible here, such as AFMT generic packets, HDMI control, DP MSE, DP SEC, DIG FE, audio source selection, AFMT 60958, and infoframe controls.

## State And Data Effects

- The chunk itself has no mutable C state and allocates no storage.
- Its constants define how downstream code extracts or updates hardware state in 32-bit display registers.
- Incorrect masks or shifts would affect MMIO programming for HDMI, TMDS, DP link training, DP secondary packets, MST allocation, audio packets, infoframes, CRC status, and interrupt/status acknowledgement fields.
- Some visible fields are stateful hardware controls or status/ack bits, for example `HDMI_ERROR_ACK`, `AFMT_AUDIO_FIFO_OVERFLOW_ACK`, `AFMT_AZ_AUDIO_ENABLE_CHG_ACK`, DP CRC controls/results, DP MSE SAT status, and update-pending bits. Consumers must preserve the semantic distinction between enable, status, mask, update, and ack fields.

## Dependencies

- This header depends on the generated DCE 12.0 register-address metadata in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_offset.h`, which supplies matching `mm<REGISTER>` and `mm<REGISTER>_BASE_IDX` definitions.
- Runtime consumers depend on AMD Display Core register helpers, especially token-pasting field helpers such as `FD(reg_field)` in `dm_services.h` and register-list construction macros such as `SR`/`SRI` in DCE120 resource code.
- The generated names must match structure fields in per-hardware register tables such as stream encoder, timing generator, IRQ, GPIO, audio, link encoder, and resource objects.
- Similar ASIC-generation headers (`dce_10_0_sh_mask.h`, `dce_11_0_sh_mask.h`, later `dcn_*_sh_mask.h`) provide related but not always identical register fields. Consumers must include the version matching the active ASIC generation.

## Risks And Invariants

- Mask/shift pairs are the core invariant. Most fields must have both `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`; chunk boundaries can split pairs, so this slice should not be treated as a standalone complete API.
- The `_MASK` constants are raw bit positions in a 32-bit register, not already shifted logical values. Consumers usually clear with the mask, shift logical input by `__SHIFT`, then mask or merge into the register value.
- Field names that already end in `MASK` generate names such as `HDMI_ERROR_MASK_MASK`; these are intentional generated symbols and should not be normalized by hand.
- Instance prefixes (`DIG4`, `DP4`, `DIG5`, `DP5`, `DIG6`) encode hardware block instance identity. Mixing a field macro from one instance with an address from another can compile but program the wrong bit layout if an instance diverges.
- Several fields have write-to-clear/update/ack-like semantics. A bad read-modify-write sequence can lose HDMI/AFMT/DP status, leave pending bits uncleared, or trigger unwanted packet updates.
- The visible `DP4` and `DP5` blocks are highly parallel. Copy/paste or generator drift between instances would be hard to detect through compilation alone because names remain syntactically valid.

## Unresolved Cross-Chunk References

- The preceding lines contain earlier `DIG4` definitions, including the register comment for `DIG4_HDMI_ACR_48_0` at line 42138 and the earlier `DIG4` HDMI/control/infoframe blocks not visible in this range.
- The following lines complete `DIG6_TMDS_CTL_BITS` with `TMDS_CTL1_MASK`, `TMDS_CTL2_MASK`, and `TMDS_CTL3_MASK`, then continue into the rest of the `DIG6` TMDS/DC balancer and later DCE 12.0 mask definitions.
- The header guard, license, and earlier generated families are outside this chunk.
- Companion address definitions in `dce_12_0_offset.h` are required to map these masks to real MMIO offsets.
- Hardware-specific field semantics and legal values are not encoded here; they require the matching enum headers, hardware documentation, and the downstream display/audio/link programming paths.
