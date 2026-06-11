## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_sh_mask.h`

This chunk is a hardware register field-definition header for AMD DCN 4.2 display blocks. It contains only preprocessor constants: each visible register field has a `__SHIFT` value and a corresponding `_MASK` value used to compose, extract, or update bitfields in MMIO registers. The chunk begins mid-definition and ends mid-definition, so it is a partial view of the file.

Important visible blocks:

- `DIG3_*` tail: TMDS control, feedback, sync character patterns, DC balancer, TMDS control-bit generation, and `DIG3_DIG_VERSION`.
- `DP3_*`: DisplayPort link/video/audio/secondary-data controls for DP instance 3, including link training status, pixel format, MSA timing/colorimetry, DPHY controls, CRC, TU size, secondary packets, MST/MSE slot allocation, MSO, ALPM, AUX-less ALPM, symbol counters, panel replay, and fast training.
- `VPG4_*`: generic packet access/data registers, frame/immediate update controls for generic packets 0-14, generic packet status, VPG memory power, and ISRC packet data access.
- `APG4_*`: audio packet generator debug control and APG memory power fields.
- `DME4_*`: metadata engine control, double-buffer state, missed-transmission flags, and memory power state.
- `DIG4_*`: front-end/back-end DIG controls, clocks, FIFO, CRC, HDMI metadata/control/status/audio/ACR/VBI/infoframe/generic packet controls, TMDS controls, and version.
- `DP4_*`: start of the same DP register-field pattern as `DP3_*`, for DP instance 4; the chunk cuts off during `DP4_DP_MSO_CNTL1`.

Dependencies are implicit: this header depends on consumers using the AMD register programming convention of pairing `FIELD__SHIFT` and `FIELD_MASK` macros. No functions, types, includes, enums, or runtime logic are visible here. The constants are intended for other DRM/AMD display code that performs read-modify-write operations against ASIC registers.

Integration role: this file is part of the low-level register ABI between the AMDGPU DC driver and DCN 4.2 display hardware. It does not define policy; it supplies exact bit positions for HDMI, DisplayPort, TMDS, metadata, packet, power, FIFO, CRC, training, and status programming. The repeated `DP3`/`DP4` and `DIG3`/`DIG4` naming indicates per-link/per-DIG instance specialization using identical or near-identical layouts.

Risks and gotchas:

- Correctness depends entirely on generated mask/shift values matching hardware documentation; a single wrong bit can corrupt unrelated fields.
- Some names naturally produce doubled suffixes such as `*_MASK_MASK`, meaning the field itself is named `..._MASK`; consumers must not treat that as a typo.
- Several fields look like status, pending, ack, clear, or missed flags. Callers need field-specific write semantics from hardware docs; this header alone does not say whether bits are read-only, write-one-to-clear, sticky, or self-clearing.
- Masks use `L` suffixes, including full-width values like `0xFFFFFFFFL`; consumers should keep operations in the expected unsigned register width to avoid sign-extension surprises in wider expressions.
- The chunk is partial: the first visible line is incomplete, and the final `DP4_DP_MSO_CNTL1__DP_MSO_SEC_GSP7_ENABLE_MASK` line is truncated, so this excerpt cannot establish full file structure or all field definitions.

Study notes: read these macros as data, not behavior. Group by prefix first (`DIG4`, `DP4`, etc.), then by register, then by field. For any driver code using these constants, verify that the selected instance prefix matches the hardware block being programmed and that writes preserve adjacent fields via the mask.
