## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_sh_mask.h`

This chunk is a generated register-field mask/shift header for AMD DCN 3.6 display blocks. It does not implement behavior; it supplies `*_SHIFT` and `*_MASK` macros that other driver code can use to pack/unpack MMIO register fields for DIG/HDMI/TMDS and DisplayPort instances.

Purpose and visible structure:
- `DIG0_*` covers digital frontend/backend, FIFO, HDMI packetization, audio clocking, TMDS, and debug/test-pattern controls for one display encoder instance.
- `DP1_*` covers a DP encoder block: link control, pixel format, M/N timing, steering FIFO, DPHY training/PRBS/scrambler/CRC, secondary-data packet scheduling, MSE/MSO/DSC-related knobs, ALPM, and counter/status registers.
- `DIG1_*` mirrors the earlier DIG0 pattern for a second digital encoder instance.
- `DP2_*` starts the same pattern as `DP1_*`, indicating per-instance replication across hardware blocks.
- `// addressBlock:` comments are the main map boundaries in this partial view, e.g. `dce_dc_dio_dp1_dispdec`, `dce_dc_dio_dig1_dispdec`, `dce_dc_dio_dp2_dispdec`.

Important symbols/configuration:
- Every field is represented as paired macros like `REG__FIELD__SHIFT` and `REG__FIELD__MASK`; these are intended for bitfield composition and extraction.
- HDMI packet scheduling is especially dense here: `DIG{0,1}_HDMI_GENERIC_PACKET_CONTROL[0-10]`, `...INFOFRAME...`, `...VBI_PACKET...`, `...DB_CONTROL`.
- DP link/timing control is centered around `DP1_DP_VID_*`, `DP1_DP_LINK_*`, `DP1_DP_MSA_*`, and `DP1_DP_DPHY_*`.
- Secondary-data packet routing/scheduling is extensive: `DP1_DP_SEC_CNTL*`, `DP1_DP_GSP8/9/10/11_CNTL`, `DP1_DP_SEC_METADATA_TRANSMISSION`, `DP1_DP_GSP_EN_DB_STATUS`.
- Double-buffer/update semantics are visible in registers like `DIG0_HDMI_DB_CONTROL`, `DP1_DP_DB_CNTL`, and multiple `*_PENDING`, `*_TAKEN`, `*_ACK` fields.
- The chunk ends mid-definition in `DP2_DP_DPHY_FAST_TRAINING__DPHY_RX_FAST_TRAINING_CAPABLE_MASK`, so DP2 coverage here is incomplete.

Dependencies and integration role:
- This header depends on external register access/bitfield helper code, but those helpers are not visible in the chunk.
- Integration is compile-time only: other AMD DRM display code likely includes this header to program hardware registers without hardcoding literal bit positions.
- The repeated DIG/DP instance naming suggests the broader driver selects the correct block by encoder/pipe instance, then uses the corresponding macros from this header.

Risks:
- No type safety or semantic guardrails: using the wrong instance family (`DIG0_*` vs `DIG1_*`, `DP1_*` vs `DP2_*`) would still compile.
- Repetitive generated macros increase copy/paste misuse risk when programming adjacent blocks with nearly identical fields.
- The many `*_PENDING`, `*_ACK`, `*_MASK_MASK`, and `*_DISABLE` names are easy to misread; register sequencing bugs are plausible in consumer code.
- This chunk is partial and truncates a macro, so it should not be treated as a complete map of `dcn_3_6_0_sh_mask.h`.

Study notes:
- Read this file by address block, not linearly; each block is effectively a per-IP/per-instance register field catalog.
- DIG blocks are mostly output formatting and HDMI/TMDS plumbing; DP blocks add link training, transport timing, secondary packets, and power-management fields.
- The strongest signals for runtime behavior are the status/handshake fields: `*_STATUS`, `*_PENDING`, `*_TAKEN`, `*_ACK`, `*_COMPLETE`, `*_MISSED`, `*_ERROR`.
- There are no functions, tests, or build rules in this chunk; all behavioral meaning comes from how other source files consume these macros.
