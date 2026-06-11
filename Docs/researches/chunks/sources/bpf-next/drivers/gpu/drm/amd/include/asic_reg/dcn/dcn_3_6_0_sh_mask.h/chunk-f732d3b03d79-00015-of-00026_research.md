## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_sh_mask.h`

Partial view of a generated-style AMD DCN 3.6 register bitfield header. This chunk defines `__SHIFT` and `_MASK` constants for DisplayPort/HDMI/DIG register fields, not executable logic. The chunk starts mid-line (`00000001L`), so earlier context and the containing include guard are not visible.

Purpose: provide symbolic bit positions and masks for programming or reading display engine hardware registers. The visible blocks cover `DP2`, `DIG2`, `DP3`, and start of `DIG3`, with address block comments such as `dce_dc_dio_dig2_dispdec`, `dce_dc_dio_dp3_dispdec`, and `dce_dc_dio_dig3_dispdec`.

Important symbol groups:
- `DP2_*` and `DP3_*`: DisplayPort link, stream, PHY, secondary-data packet, MST/MSE, MSO, DSC, ALPM, AUX-less ALPM, GSP, metadata, MSA timing, CRC, fast-training, and double-buffer control fields.
- `DIG2_*` and `DIG3_*`: digital front-end/back-end, FIFO, CRC/test-pattern, HDMI packet/control/status, ACR audio clock regeneration, AFMT, TMDS control, and generic packet scheduling fields.
- Repeated field patterns appear across instances, e.g. `DP2_DP_SEC_CNTL*` mirrors `DP3_DP_SEC_CNTL*`; `DIG2_DIG_FE_*` mirrors `DIG3_DIG_FE_*`.
- Status/ack/clear fields are common: examples include `*_SEND_PENDING`, `*_DEADLINE_MISSED`, `*_ACK`, `*_CLEAR`, `*_DB_PENDING`, `*_DB_TAKEN`, and interrupt masks.
- Some names intentionally include repeated suffixes such as `DPHY_FAST_TRAINING_COMPLETE_MASK_MASK` and `HDMI_ERROR_MASK_MASK`, because the hardware field itself is named `..._MASK`.

Dependencies and integration role: this header depends only on the C preprocessor. It is ABI/binary-tooling relevant because the numeric constants encode the hardware register layout. Any consuming register-access helper can combine these masks and shifts to update individual fields without hard-coded bit arithmetic.

Risks:
- Incorrect mask/shift values would directly misprogram display hardware: link training, stream enablement, packet timing, FEC/ALPM, HDMI metadata, or audio timing could break.
- Multi-instance duplication raises drift risk: `DP2`/`DP3` and `DIG2`/`DIG3` fields should remain consistent where hardware blocks are meant to match.
- Status/control fields share registers; write-one-to-clear or ack-style fields need careful use by consumers, especially `*_ACK`, `*_CLR`, interrupt, and double-buffer bits.
- Wide masks using high bits, e.g. `0x80000000L` and `0xFFFF0000L`, should be handled with unsigned-width awareness in consumers to avoid signed promotion surprises.
- Because this chunk starts and ends mid-file, no include guards, generation source, or companion address definitions are visible here.

Study notes:
- Treat this file as a register schema, not hand-authored business logic.
- Read each `//REGISTER_NAME` comment as the parent register; following macros define fields in that register.
- Field extraction pattern is generally `(value & FIELD_MASK) >> FIELD__SHIFT`; field insertion requires clearing `FIELD_MASK` first, then shifting masked input.
- The visible chunk is useful for studying AMD display output paths: DP PHY/link setup, MST slot allocation, secondary data packets, HDMI infoframes/generic packets, TMDS, FIFO, and ALPM power-state control.
