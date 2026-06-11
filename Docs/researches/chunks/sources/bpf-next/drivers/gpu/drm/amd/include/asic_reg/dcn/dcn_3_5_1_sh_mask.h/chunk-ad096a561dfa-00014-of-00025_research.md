## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_sh_mask.h`

This chunk is a partial view of an AMD DCN 3.5.1 ASIC register bitfield header. It defines C preprocessor constants for register field shifts and masks, using the naming pattern `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. The visible region covers display output blocks for HDMI, DisplayPort, generic packet/VPG metadata handling, AFMT audio, DME metadata, and repeated DIG/DP instances.

Important symbol groups visible here:

- `DIG1_*`, `DIG2_*`: digital encoder front-end/back-end, HDMI control, TMDS control, FIFO, CRC, test-pattern, generic packet, and double-buffer control fields.
- `DP1_*`, `DP2_*`: DisplayPort link, pixel format, MSA timing/colorimetry, stream enable/status, DPHY training/scrambling/CRC/FEC/PRBS, secondary-data packets, MST/MSE slot allocation, MSO, DSC, ALPM, and GSP packet control/status fields.
- `VPG2_*`: video packet generator generic packet data access, frame/immediate update controls, packet status, memory power, ISRC and MPEG infoframe data fields.
- `AFMT2_*`: audio formatter controls for HDMI/DP audio packets, channel status, audio infoframes, CRC, test ramps, status, source selection, and memory power.
- `DME2_*`: metadata engine enable, requestor ID, stream type, double-buffer state, missed-transmission status, and memory power controls.

The constants encode hardware ABI details: bit positions and masks for 32-bit MMIO register fields. Driver code elsewhere likely combines these with register addresses and accessor macros to read, write, set, clear, or poll fields without hardcoding numeric bit layouts. The `DIG1`/`DIG2` and `DP1`/`DP2` repetition suggests per-link/per-encoder instances with mostly identical field layouts.

Dependencies are implicit rather than expressed in this chunk: the header itself contains only `#define`s and depends on consumers using the matching register-address header and AMD display register access helpers. The `L` suffix on masks makes these long integer constants, which matters for C macro arithmetic and type promotion in low-level register code.

Risks are mostly maintenance and hardware-correctness risks. A wrong shift or mask can silently program the wrong hardware field, break link training, corrupt audio/video info packets, mishandle double-buffer updates, or cause polling/acknowledgement logic to wait on the wrong status bit. Fields with similar names such as `*_MASK_MASK`, `*_ACK`, `*_CLR`, `*_PENDING`, and `*_TAKEN` are easy to misuse. Repeated per-instance blocks also invite copy/paste drift between `DIG1`/`DIG2` and `DP1`/`DP2`.

Study notes: treat this file as generated or specification-derived register metadata, not business logic. Read it alongside the consumer macros/functions that use these names. The most important concepts in this chunk are double-buffer update state, HDMI/DP secondary packet scheduling, DP link/PHY training, audio formatter packet generation, and metadata transmission paths. For debugging, map a failing behavior to its block first: HDMI generic packet issues to `DIG*_HDMI_GENERIC_*`, DP link training to `DP*_DP_DPHY_*`/`DP*_DP_LINK_*`, audio to `AFMT*` or `DP*_DP_SEC_AUD_*`, and metadata to `DME*`/`VPG*`.
