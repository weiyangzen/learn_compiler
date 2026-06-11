## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_sh_mask.h`

This chunk is a generated AMD DCN 3.5 register bitfield header. It contains C preprocessor constants for register field shifts and masks, primarily for display/audio packet generation and link output blocks. The visible content is data-only: no functions, types, includes, conditionals, or executable logic appear in this slice.

Important symbol groups visible:

- `VPG0_*` / `VPG1_*`: video packet generator fields for generic packets, frame/immediate update controls, status, ISRC data, MPEG infoframes, and VPG memory power state.
- `AFMT0_*` / `AFMT1_*`: audio formatter fields for HDMI/DP audio packet controls, HDMI audio infoframes, IEC 60958 channel status words, CRC, ramp/test controls, status, source selection, and memory power.
- `DME0_*` / `DME1_*`: display metadata engine controls, including metadata engine enable, stream type, double-buffer pending/taken/clear/disable, missed transmission flags, and memory power.
- `DIG0_*` / `DIG1_*`: digital front-end/back-end and HDMI/TMDS controls, including source selection, FIFO control, CRC/test patterns, HDMI packet generation, ACR values, DB control, clocks, soft reset, TMDS control characters, DC balancer, and sync patterns.
- `DP0_*`: DisplayPort link/video/secondary-data-path controls, including link training status, pixel format, MSA timing/misc/VBID, DPHY/FEC/scrambler/CRC/PRBS/fast training, secondary packet controls, MST/MSE slot allocation, MSO, DSC, ALPM and AUX-less ALPM, and GSP8-GSP11 secondary packet controls.

Dependencies are implicit. These macros are meant to be consumed by AMDGPU display code that performs MMIO register programming, likely through register helper macros that combine `*_MASK` and `*_SHIFT` values. The naming convention encodes `instance_register__field_{SHIFT,MASK}`, allowing common code to use token-pasting or register tables for multiple hardware instances.

Integration role: this header is part of the ASIC register-description layer for DCN 3.5. It provides ABI-relevant hardware register bit layouts used by the DRM AMD display driver to program HDMI, DisplayPort, audio, metadata, test, power, and packet-generation behavior. The visible repeated `0` and `1` instance blocks indicate per-pipe/per-DIG replicated hardware units with mostly identical field layouts.

Risks and caveats:

- The chunk begins mid-definition (`G_ISRC1_2_DATA__...`) and ends on a lone `#`, so this is not a complete file view.
- Values are hardware-contract constants; incorrect masks or shifts can silently corrupt unrelated register fields.
- Many fields are status/ack/pending bits, so write semantics may differ from ordinary configuration fields even though this header only exposes bit positions.
- Some macro names contain repeated suffixes such as `MASK_MASK`, reflecting fields named `*_MASK`; consumers must distinguish field names from the generated mask suffix.
- The macros use `L`-suffixed constants. Call sites should use unsigned-width-aware helpers where necessary, especially for high-bit masks like `0x80000000L`.

Study notes: read this file as a register map, not as hand-authored logic. The core pattern is always `FIELD__SHIFT` plus `FIELD_MASK`; writing a field generally means clearing `MASK`, shifting the value by `SHIFT`, and OR-ing it back. Pay attention to instance prefixes (`0` vs `1`) and protocol blocks (`HDMI`, `DP`, `TMDS`, `AFMT`, `VPG`, `DME`) because the same conceptual packet or status path appears in multiple transport-specific forms.
