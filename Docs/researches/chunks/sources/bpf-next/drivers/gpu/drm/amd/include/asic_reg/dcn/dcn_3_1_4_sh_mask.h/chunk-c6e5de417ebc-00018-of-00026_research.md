## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_sh_mask.h`

This chunk is a generated-style AMD DCN 3.1.4 register field header. It defines C preprocessor constants for MMIO bitfield shifts and masks, using the naming pattern `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. There is no executable logic here; the file’s purpose is to let driver code pack, update, and test display hardware register fields without hard-coded bit arithmetic.

Important visible register groups:

- `DIG2_*` and `DIG3_*`: HDMI/DIG encoder controls, including generic packet send/continuous/line-reference bits, HDMI DB control, ACR CTS/N values, AFMT clock enable/status, TMDS test/control fields, backend enable/source selection, and force-disable bits.
- `DP2_*` and beginning of `DP3_*`: DisplayPort stream/link/PHY controls, MSA timing/colorimetry, video M/N timing, stream enable/status, interrupt control, FEC/scrambler/training/test patterns, CRC, MST/MSE slot allocation, secondary packet controls, MSO, DSC, ALPM, and GSP8-GSP11 packet controls.
- `VPG3_*`: Video packet generator generic-packet data access, frame/immediate update triggers and pending bits, generic status/conflict bits, ISRC and MPEG infoframe fields, and VPG memory power controls.
- `AFMT3_*`: Audio formatter controls for HDMI/DP audio packets, audio infoframes, IEC 60958 channel-status fields, CRC, test ramp generation, FIFO/status acknowledgements, audio source selection, and AFMT memory power.
- `DME3_*`: Metadata engine control and memory power fields, including DB pending/taken/disable and transmission-missed status/clear fields.

Dependencies are implicit rather than visible: this header is meant to be included by AMD DRM display code that already knows register addresses and uses these masks/shifts with register access helpers. The constants themselves depend only on the C preprocessor and integer literals; most masks use an `L` suffix and assume 32-bit register fields.

Integration role: this is ABI/binary-tooling-relevant hardware interface data. Correct masks and shifts are required for programming display packets, HDMI/DP link behavior, audio metadata, double-buffered register updates, low-power states, and status/interrupt acknowledgements. The repeated `DIG2`/`DIG3` and `DP2`/`DP3` blocks show per-instance register layouts with mostly identical field maps.

Risks and caveats:

- The chunk begins mid-definition (`E_MASK`) and ends mid-`DP3_DP_DPHY_SYM2`, so it is not standalone.
- The file is highly repetitive and likely generated; manual edits risk one-instance drift between `DIG2`/`DIG3` or `DP2`/`DP3`.
- Several fields are status/ack/clear/pending style (`*_ACK`, `*_CLR`, `*_PENDING`, `*_TAKEN`), where incorrect read/write semantics could cause missed events or stuck updates in caller code.
- Mask/shift mismatches would silently corrupt unrelated bits; multi-bit masks such as timing, line number, MSA, MSE slot, ALPM interval, and audio fields need careful width validation.
- Similar-looking names such as `*_MASK_MASK` are intentional field names for interrupt masks, but easy to misread.

Study notes: treat this file as a register schema, not driver behavior. To understand usage, search for the exact register-field prefixes in code that performs `REG_SET`, `REG_UPDATE`, or equivalent AMD DCN register helper calls. Pay special attention to packet-update paths, DP secondary-data-packet programming, HDMI generic packet handling, and audio formatter setup, since this chunk provides the low-level field vocabulary those paths rely on.
