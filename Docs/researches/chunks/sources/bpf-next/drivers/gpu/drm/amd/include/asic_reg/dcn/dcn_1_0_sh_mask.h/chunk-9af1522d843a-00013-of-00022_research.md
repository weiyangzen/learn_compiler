## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_1_0_sh_mask.h` (chunk `chunk-9af1522d843a-00013-of-00022`)

- **Purpose:** This chunk is a generated register bitfield header for AMD DCN 1.0 display hardware. It defines `__SHIFT` and `__MASK` macros for MMIO register fields, letting driver code pack/unpack control and status bits without hardcoding literals.

- **Visible hardware blocks:**
  - Tail of `DP_AUX5_AUX_GTC_SYNC_STATUS`.
  - Full `dce_dc_dio_dp_aux6_dispdec` block: `DP_AUX6_*` for AUX controller enable/reset, SW/LS transactions, arbitration, interrupts, PHY TX/RX tuning, and GTC sync error/status.
  - Full `dce_dc_dio_dig0_dispdec` block: `DIG0_*` for digital frontend/backend, HDMI packetization, AFMT audio/infoframes/ISRC/generic packets, TMDS controls, CRC/test patterns, lane enables.
  - Full `dce_dc_dio_dp0_dispdec` block: `DP0_*` for DP link/video control, MSA timing, DPHY training/scrambling/CRC/PRBS, secondary data packet scheduling, MSE/MST slot allocation, DSC enable.
  - Start of mirrored `dce_dc_dio_dig1_dispdec` block, which repeats the DIG0-style encoder/audio/HDMI register layout for a second instance.

- **Important symbols/configuration patterns:**
  - Naming is uniform: `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
  - AUX transaction error/status bits are granular: timeout, overflow, HPD disconnect, invalid start/stop/sync, NACK, reply byte count.
  - `DP_AUX6_AUX_ARB_CONTROL` exposes shared AUX register ownership between SW and DMCU; some fields intentionally alias the same bit positions with different semantic names.
  - `DIG0/DIG1_HDMI_*` and `DIG0/DIG1_AFMT_*` cover audio clocking, ACR, infoframes, MPEG/ISRC/generic packets, IEC 60958 channel-status words, CRC, and test ramp generation.
  - `DP0_DP_SEC_*` macros define enable/send/line-number control for DP secondary packets (`ASP`, `ATP`, `AIP`, `ACM`, `GSP0-7`, `MPG`, `ISRC`).
  - `DP0_DP_MSE_*` registers expose multi-stream scheduling/allocation state.
  - `DP0_DP_DSC_CNTL__DP_DSC_EN_MASK` shows DSC is represented here only as a simple enable bit in this chunk.

- **Dependencies and integration role:**
  - This header depends on companion register-offset headers and driver helper macros/functions that apply masks and shifts when reading/writing registers.
  - It is part of the ABI between DC display driver code and ASIC register layout; any users of AUX, HDMI/TMDS, AFMT audio, DP link training, MST/MSE, or DSC programming for DCN 1.0 will consume these constants.
  - The repeated DIG0/DIG1 layouts indicate per-instance encoder programming, while `DP_AUX6`/`DP0` expose separate AUX and DP link engines.

- **Risks / caveats:**
  - No type safety or semantic validation: incorrect mask/shift pairing silently programs wrong bits.
  - Repetition across hardware instances invites copy/paste mistakes in consuming code.
  - Aliased definitions in arbitration fields can obscure whether code is checking “request” vs “pending request” semantics.
  - The chunk is partial: it starts in the middle of one macro block and ends mid-token (`#de`), so conclusions should stay limited to the visible register families.

- **Study notes:**
  - Treat this file as a hardware description table, not logic.
  - The `addressBlock:` comments are the best structural guide; read per block, then per register family.
  - For understanding call flows, start from consuming code that writes `*_CONTROL`, polls `*_STATUS`, and acks `*_INTERRUPT_CONTROL`/`*_ACK` bits using these macros.
