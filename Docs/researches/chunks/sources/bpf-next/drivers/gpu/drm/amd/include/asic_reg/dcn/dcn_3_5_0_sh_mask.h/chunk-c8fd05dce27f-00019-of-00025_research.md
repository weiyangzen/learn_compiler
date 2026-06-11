## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_sh_mask.h`

This chunk is a generated-style AMD DCN 3.5.0 register bitfield header. It defines only preprocessor constants: `__SHIFT` bit positions and `MASK` values for display/MMIO register fields. There are no functions, types, includes, or runtime logic visible here.

Important visible register groups include `DP_STREAM_ENC1/2/3`, `APG1/2/3`, `DME6/7/8`, `VPG6/7/8`, `DP_SYM32_ENC1/2/3`, `DP_LINK_ENC1`, and `DP_DPHY_SYM321`. These cover DisplayPort stream encoder clock/input/audio controls, audio packet generator reset/status/CRC/memory power, metadata engine control, video packet generator generic packet/update/status registers, symbol encoder video/SDP/audio/metadata/CRC controls, link encoder clocking, and DP DPHY symbol lane/rate/SAT/test-pattern/CRC/error fields.

The configuration surface is entirely bit layout data. Common patterns are paired macros such as `FIELD__SHIFT` and `FIELD_MASK`; indexed hardware blocks are repeated with near-identical layouts across instances, for example `DP_SYM32_ENC1_*`, `DP_SYM32_ENC2_*`, `DP_SYM32_ENC3_*`, and `VPG6_*`, `VPG7_*`, `VPG8_*`. Full-register fields use `0xFFFFFFFFL`; byte-lane packet fields use masks like `0x000000FFL`, `0x0000FF00L`, etc.; status/control fields often use single-bit masks.

Dependencies are implicit: this header is meant to be consumed by AMDGPU/DCN register access code that combines these masks and shifts with register addresses from related ASIC register headers. The integration role is hardware ABI description: these constants let driver code pack, update, and decode DCN display engine registers without hardcoding bit arithmetic at call sites.

Main risks are mechanical accuracy and type handling. A wrong mask or shift can silently program the wrong MMIO bits, affecting clocks, stream enablement, audio packets, metadata, CRC, or error status handling. Repeated instance blocks are especially prone to copy/generation mistakes. Masks such as `0x80000000L` and `0xFFFFFFFFL` should be handled with care in expressions so sign/width assumptions do not leak into field operations.

Study notes: read this file as data, not behavior. Track register family prefixes first, then field names. The `*_PENDING`, `*_STATUS`, `*_RESET_DONE`, and `*_ERROR_STATUS` fields indicate polling/diagnostic surfaces, while `*_ENABLE`, `*_RESET`, `*_DOUBLE_BUFFER_ENABLE`, and `*_TRANSMISSION_LINE_NUMBER` fields indicate programming controls likely used by display enable and packet scheduling paths elsewhere.
