## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_sh_mask.h`

This chunk is a generated-style AMD DCN 4.2 register bitfield header. It contains only preprocessor constants: each hardware register field is represented as `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. The chunk is partial: it starts mid-definition near `RN_MASK` and ends mid-`DIG3_TMDS_CONTROL_CHAR`, so include guards, top-level context, and later fields are not visible.

Important visible register groups:

- `DIG2_*`: digital encoder instance 2 controls for HDMI, TMDS, FIFO, test patterns, audio clocking, backend/frontend selection, ACR values, generic HDMI packet scheduling, double-buffer status, and HDMI metadata.
- `DP2_*`: DisplayPort instance 2 controls for link state, pixel format, MSA timing/colorimetry, stream enable, DPHY/FEC/scrambler/CRC/PRBS, transfer unit sizing, secondary-data packets, MST/MSE slot allocation, ALPM/auxless ALPM, panel replay, fast training, symbol counters, and GSP packet handling.
- `VPG3_*`: video packet generator instance 3 fields for generic packet data access, frame/immediate update controls, pending status, ISRC data, conflicts, and memory power.
- `APG3_*`: audio packet generator instance 3 fields for reset/enable, DP audio stream ID, debug audio generation, ACP/audio-info packet source, IEC 60958 channel-status fields, audio CRC, ramp debug generation, status, DTO settings, and memory power.
- `DME3_*`: metadata engine instance 3 fields for HUBP requestor ID, enable, stream type, double-buffer state, missed transmission state, and memory power.
- `DIG3_*`: digital encoder instance 3 begins here, mirroring much of `DIG2_*`: frontend clock/control, CRC, test pattern, FIFO, HDMI metadata/control/status, ACR, packet controls, backend/TMDS setup. The visible chunk cuts off during `DIG3_TMDS_CONTROL_CHAR`.

Dependencies are implicit: this header is meant to be included by AMD DRM/DC display code that performs MMIO register updates using these masks and shifts. The `addressBlock:` comments identify hardware register blocks, but there are no functions, structs, includes, or build rules in this chunk.

Integration role: these constants are ABI/binary-tooling relevant because they encode the exact hardware bit layout expected by the driver. Callers combine masks and shifts to read, write, poll, acknowledge, or clear hardware fields such as `*_PENDING`, `*_ACK`, `*_ENABLE`, `*_RESET`, `*_STATUS`, and `*_LINE_NUM`.

Risks and gotchas:

- Values must match the ASIC register spec exactly; a one-bit error can program the wrong hardware field.
- Some names are mechanically awkward, e.g. `*_MASK_MASK`, because the field itself is named `MASK`.
- Many register layouts repeat across instances (`DIG2` and `DIG3`) with only the instance number changed; edits should preserve this generated symmetry.
- The constants use `L` suffixes and 32-bit-looking masks, including high-bit values like `0x80000000L`; consumers should use appropriate unsigned/register-width types.
- This is a partial chunk, so do not assume the file’s complete coverage or guard structure from this view alone.

Study notes: read the macro name from left to right as `block/register instance -> register -> field -> shift or mask`. `SHIFT` gives the bit offset; `MASK` gives the already-positioned field mask. Common programming flow is mask out the field, shift the desired value into position, then OR it into the register value.
