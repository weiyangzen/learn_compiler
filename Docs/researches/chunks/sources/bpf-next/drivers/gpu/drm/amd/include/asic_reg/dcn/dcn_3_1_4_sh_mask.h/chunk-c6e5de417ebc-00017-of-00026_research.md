## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_sh_mask.h`

This chunk is a generated-style AMD DCN 3.1.4 register shift/mask header. It contains `#define` constants for bit positions (`__SHIFT`) and bit masks (`_MASK`) used by AMDGPU DRM display code when programming hardware registers. The visible portion covers display pipe instances `DIG1`/`DP1` and begins `DIG2`, plus duplicated VPG/AFMT/DME blocks for instance 1 and 2.

Important symbol groups:
- `VPG1_*` / `VPG2_*`: Video packet generator fields for generic packet data, frame/immediate update control, pending bits, conflict status, memory power, ISRC, and MPEG infoframe bytes.
- `AFMT1_*` / `AFMT2_*`: Audio formatter register fields for HDMI/DP audio packets, IEC 60958 channel status, audio infoframes, CRC, test ramps, status, FIFO/error acknowledgement, audio source select, and memory power.
- `DME1_*` / `DME2_*`: Metadata engine controls, including HUBP requestor ID, enable, stream type, double-buffer pending/taken/clear/disable, missed-transmission status, and memory power controls.
- `DIG1_*` / `DIG2_*`: Digital encoder frontend/backend, HDMI, TMDS, FIFO, CRC, test pattern, metadata packet, DB control, and audio clock fields.
- `DP1_*`: DisplayPort link, pixel format, MSA timing/colorimetry, video stream, DPHY, CRC, fast training, secondary-data packet control, MST/MSE, MSO, DSC, GSP packet controls, ALPM, and AUX-less ALPM fields.

Dependencies are implicit C preprocessor usage only. The header provides constants consumed by lower-level AMD display register access macros/functions elsewhere, likely paired with address definitions from nearby `*_offset.h`/`*_sh_mask.h` files. There are no functions, types, includes, or runtime logic in this chunk.

Integration role: this file is part of the hardware ABI boundary between the driver and DCN 3.1.4 display registers. Callers combine a field value with the matching `__SHIFT` and `_MASK` to read/modify/write MMIO registers. The repeated instance prefixes encode per-display-engine register layouts while preserving identical field names for generic register programming tables.

Risks:
- These values must exactly match the ASIC register specification; a single wrong mask or shift can silently program the wrong hardware bit.
- Several control/status patterns include write-one/clear-like fields such as `*_ACK`, `*_CLR`, `*_TAKEN_CLR`, and pending/status bits; misuse in callers can clear events or race double-buffer updates.
- The visible chunk starts mid-definition and ends mid-line, so file-level guards, includes, provenance comments, and the completion of `DIG2_HDMI_GENERIC_PACKET_CONTROL0` are not visible here.
- Repetition across instances is high; manual edits would be error-prone and should be avoided unless regenerated from the authoritative register database.

Study notes:
- Treat prefixes as hierarchy: instance/block/register/field, e.g. `DP1_DP_DPHY_FAST_TRAINING_STATUS__DPHY_FAST_TRAINING_COMPLETE_ACK_MASK`.
- Fields using `_PENDING`, `_STATUS`, `_ACTIVE`, `_MISSED`, `_ERROR`, or `_DONE` are readback/status-sensitive and should be checked against caller polling or interrupt logic.
- HDMI generic packets support slots `0..14`; DP secondary-data GSP controls visibly support `0..11`, with separate compact control/status registers for GSP8-GSP11.
- Many fields are packed byte-wise or halfword-wise (`0xFF`, `0xFFFF`) for infoframe/timing payloads; these are likely used with register field helper macros rather than direct literals.
