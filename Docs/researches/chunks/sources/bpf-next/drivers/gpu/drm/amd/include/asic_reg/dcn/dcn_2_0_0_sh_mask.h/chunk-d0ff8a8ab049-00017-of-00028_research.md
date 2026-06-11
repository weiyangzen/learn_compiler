## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_sh_mask.h` (chunk)

- **Purpose:** This chunk is a register bitfield definition header for AMD DCN 2.0 display hardware. It provides `__SHIFT` and `MASK` macros used to pack/unpack MMIO register fields for digital output (`DIG*`) and DisplayPort (`DP*`) blocks.

- **Visible register families:**
  - `DIG0_*` and `DIG1_*`: audio formatter (`AFMT`), HDMI packet/control, TMDS serializer/control, digital front/back-end control, lane enable, metadata, CRC/test pattern, FIFO/debug, force-disable.
  - `DP0_*` and `DP1_*`: link control/status, pixel format/MSA timing, video stream control, TU/steer FIFO, DPHY training/scrambler/PRBS/CRC/FEC, secondary-data-packet scheduling, MSE/MSO/DSC support, ALPM.
  - `addressBlock:` comments split the macros by hardware sub-block such as `dce_dc_dio_dp0_dispdec`, `dce_dc_dio_dig1_dispdec`, and `dce_dc_dio_dp1_dispdec`.

- **Important symbols/configuration patterns:**
  - Every field is expressed as paired `FOO__BAR__SHIFT` and `FOO__BAR_MASK` macros; consumers can form values with `(value << SHIFT) & MASK`.
  - Audio/metadata packet payloads are byte-addressed across sequential registers, e.g. `DIGx_AFMT_GENERIC_[0..7]`, `DIGx_AFMT_ISRC*`, `DIGx_AFMT_AUDIO_INFO*`, `DIGx_AFMT_60958_*`.
  - HDMI control covers ACR/N/CTS, infoframes, generic packets, GC/AVMUTE, deep color, scrambling, metadata packet scheduling.
  - DP control covers training state, lane count, M/N video timing generation, MSA/VBID fields, FEC, fast training, PRBS/scrambler/CRC instrumentation, secondary packet framing, MSE slot allocation, DSC byte/slice configuration, and ALPM sleep/standby triggers.

- **Dependencies:** No functions or structs are visible here. The header depends on external register-address definitions and register-access helpers elsewhere in the driver; this file only contributes field positions/masks. The repeated naming strongly suggests it is consumed by low-level encoder/link programming code rather than standalone logic.

- **Integration role:** This is ABI/binary-tooling-relevant because it encodes the exact hardware register layout. Any caller programming HDMI/DP encoders, audio packets, link training, DSC/MST/MSO features, or debug/test flows will rely on these constants matching silicon documentation exactly.

- **Risks:**
  - Pure macro interface: no type safety, range checking, or semantic grouping.
  - Very high duplication across `DIG0`/`DIG1` and `DP0`/`DP1`; fixes must stay synchronized.
  - A single wrong shift/mask silently corrupts hardware programming.
  - Chunk begins mid-token (`E4_MASK`), so this is not a complete view of the file; nearby definitions may contextualize the first visible lines.

- **Study notes:**
  - Read this as generated hardware description data, not hand-written control flow.
  - Follow by subsystem: `AFMT/HDMI` for audio/infoframes, `TMDS` for HDMI/DVI electrical encoding, `DPHY` for link training/PHY behavior, `SEC/MSE/DSC` for advanced DP packetization/compression.
  - The strongest signal in this chunk is feature surface area: DCN 2.0 here exposes HDMI audio/infoframe machinery plus DP FEC, fast training, MST/MSE, DSC, and low-power link control.
