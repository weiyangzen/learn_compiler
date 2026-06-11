## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_sh_mask.h`

This chunk is a generated register-field definition header for AMD display hardware blocks in DCN 2.0. It contains only C preprocessor constants, following the standard pattern `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD__MASK`, so driver code can encode/decode MMIO register bitfields without hardcoding literals.

Purpose and major symbol groups:
- `DIG5_*`: digital encoder block fields for front-end/back-end control, TMDS/HDMI packetization, audio formatter (`AFMT`), metadata engine (`DME`), FIFO/CRC/test-pattern handling, lane enable, and double-buffer control. Visible registers show how one DIG instance exposes HDMI infoframes, audio packets, generic packets, Dolby/metadata toggles, and TMDS signaling knobs.
- `DP5_*`: DisplayPort encoder/link block fields. The chunk covers link status/control, pixel format/MSA timing, video M/N generation, framing, DPHY training/CRC/PRBS/scrambler controls, secondary packet scheduling, MST/MSE slot allocation, DSC configuration, metadata transmission, and ALPM power-state signaling.
- `DC_*`, `UNIPHY*`, `DCIO_*`: lower-level display I/O plumbing. These macros describe generic clock muxes, UNIPHY link/xbar routing, soft reset bits, write-command delays, LVTM power sequencing, PWM backlight control, and chip straps.
- `DC_GPIO_*`: GPIO/DDC/HPD/genlock pin control fields, split into `MASK`, `A`, `EN`, and `Y` register families for muxing, pull/pad behavior, enable state, and output value.

Dependencies and integration role:
- The header is self-contained at the source level: no functions, structs, or includes are visible in this chunk.
- Its practical integration role is to support register programming code that performs read/modify/write sequences against MMIO registers. These macros are meaningful only when paired with register-address definitions and bitfield helpers elsewhere.
- The `addressBlock:` comments are important map markers: they partition the file into hardware IP regions (`dce_dc_dio_dp5_dispdec`, `dce_dc_dcio_dcio_dispdec`, `dce_dc_dcio_dcio_chip_dispdec`), which is useful when tracing which driver subsystem owns a given register family.

Important study notes:
- Instance scoping matters: the prefix encodes the hardware instance (`DIG5`, `DP5`, `DDC1`..`DDC6`, `UNIPHYA`..`UNIPHYF`). Code using the wrong instance will silently program the wrong engine.
- `_SHIFT` and `_MASK` pairs are designed for packed-field composition; widths are implicit in the mask, not separately declared.
- Several clusters model update/handshake behavior rather than plain config, especially `*_DB_*`, `*_PENDING`, `*_TAKEN`, `*_ACK`, `*_SEND_PENDING`, `*_IMMEDIATE_*`. Those bits usually matter for safe frame-boundary updates.
- Audio/video sideband handling is broad here: HDMI infoframes, AFMT generic packets, DP secondary packets, metadata packets, DSC, and MST/MSE scheduling all coexist in the same mask header.

Risks and caveats from this chunk:
- This is a partial view. The chunk starts mid-token and ends mid-definition, so it should not be treated as a complete or compileable standalone file slice.
- There is no type safety or semantic checking; incorrect shift/mask pairing or writing a field into the wrong register compiles cleanly.
- Repetition across many nearly identical register families increases the chance of copy/paste mistakes in consuming code.
- Status/acknowledge bits are mixed alongside config bits; drivers must distinguish latched status from programmable control fields when using these macros.
