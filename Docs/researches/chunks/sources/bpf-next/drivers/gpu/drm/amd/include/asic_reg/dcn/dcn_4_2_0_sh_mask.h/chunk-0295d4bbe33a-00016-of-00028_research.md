## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_sh_mask.h`

This chunk is a generated-style AMD display register bitfield header for DCN 4.2.0. It defines C preprocessor constants for register field shifts and masks, using the convention:

- `REGISTER__FIELD__SHIFT`
- `REGISTER__FIELD_MASK`

The visible chunk starts mid-file and mid-line, then covers several display I/O address blocks.

Important covered register groups:

- `DC_I2C_DDC{2..5}_SPEED` / `SETUP`: DDC I2C timing, prescale, enable, clock/data drive, EDID detect, delay, and timeout fields.
- `DC_I2C_TRANSACTION{0..3}` and `DC_I2C_DATA`: I2C transaction direction, start/stop, NACK behavior, byte count, data, and index fields.
- `DC_I2C_READ_REQUEST_INTERRUPT`: per-DDC read-request status, interrupt, ack, and mask bits for DDC1-6 and VGA, plus global ack/int-type controls.
- `DIO_*`: scratch registers, DP ALPM wakeup status, DIO memory power, clock gating, reset/busy, HDMI RX status timer, PSP interrupt, and DIO enable status.
- `DIG*_STREAM_MAPPER_CONTROL`: stream-to-link target selection for DIG0-DIG4.
- `DC_PERFMON16_*`: performance counter selection, state, control, interrupt, high/low counter value access.
- `VPG0_*`: generic packet access/data, frame/immediate update controls, packet lock/conflict status, memory power, and ISRC packet data.
- `APG0_*`: audio packet generator reset/enable, debug packet generation, ACP/audio-info fields, IEC 60958 channel status fields, audio CRC, ramp generation, FIFO/status, DTO, memory power, and spare register.
- `DME0_*`: metadata engine control, double-buffer state, missed-transmission status, and memory power.
- `DIG0_*`: DIG front-end/back-end control, clock/reset, CRC, test patterns, FIFO control, HDMI metadata, HDMI packet controls, generic packet controls, ACR values, TMDS controls, and version.
- `DP0_*`: DisplayPort link/video/secondary-data controls, MSA timing, PHY training/scrambler/CRC/PRBS fields, MST/MSE slot allocation, ALPM, GSP packet controls, and AUX-less ALPM fields. The chunk ends in the middle of `DP0_DP_AUXLESS_ALPM_CNTL2`.

Dependencies are purely macro-level: this header supplies constants consumed by AMDGPU/DC register access helpers elsewhere. It does not define functions, structs, enums, or include directives in this chunk. The values are ABI/hardware-contract relevant because each mask/shift maps directly to a memory-mapped GPU register field.

Integration role: driver code can combine these macros with register addresses from companion headers to read, write, mask, and update DCN display hardware registers. The repeated indexed blocks, such as DDC2-DDC5, transaction0-3, generic packet0-14, GSP0-11, and MSE SAT entries, are intended for table-driven or macro-generated register programming paths.

Risks and gotchas:

- This file is likely generated from hardware register descriptions; manual edits risk silent hardware misprogramming.
- Many fields are status/ack/clear bits, such as `*_ACK`, `*_CLR`, `*_DONE_CLEAR`, and interrupt masks; write semantics may differ from normal configuration bits.
- Several names include doubled terms like `*_MASK_MASK`, which are intentional field names rather than typos.
- The chunk is partial: it begins and ends mid-file, so include guards, register address definitions, surrounding address blocks, and later fields are not visible.
- Constants use `L` suffixes and 32-bit masks; callers must avoid sign/width mistakes when shifting or composing values.

Study notes: read this as hardware schema, not ordinary application logic. The most useful way to navigate it is by subsystem prefix: `DC_I2C` for DDC/EDID, `DIO` for display I/O infrastructure, `DIG0` for digital encoder/HDMI/TMDS, `APG0` for audio packets, `VPG0` for video packet generation, `DME0` for metadata, and `DP0` for DisplayPort link/secondary-data behavior.
