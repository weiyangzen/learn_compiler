## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_sh_mask.h`

This chunk is a generated-style AMD DCN 4.2.0 register bitfield header. It defines `*_SHIFT` and `*_MASK` macros for display hardware register fields, mostly for HPO DisplayPort stream/link/symbol/PHY encoder instances. The visible portion is data-only C preprocessor definitions, with no functions, structs, includes, or executable logic.

Important symbol groups:

- `APG6`, `APG7`, `APG8`: audio packet generator debug and memory-power controls, including generator enable/reset, channel enable masks, test-channel disable masks, and APG memory power state/force/default low-power fields.
- `DME6`, `DME7`, `DME8`: metadata engine controls, including HUBP requestor ID, engine enable, stream type, double-buffer pending/taken/clear/disable, missed-transmission status/clear, and DME memory power controls.
- `VPG6`, `VPG7`, `VPG8`: video packet generator generic packet data access, GSP frame/immediate update controls for generic packet slots `0..14`, status/lock/conflict fields, memory power controls, and ISRC packet access/data fields.
- `DP_SYM32_ENC1` and `DP_SYM32_ENC2`: DP 32-bit symbol encoder controls for enable/reset, video FIFO, MSA double buffering, pixel format, MSA payload words, SDP/GSP packet controls, audio SDP controls, metadata packet controls, VBID, stream enable/status, panel replay, CRC, symbol counters, ALPM sleep/wake/request/interrupt controls, memory power, and spare registers.
- `DP_LINK_ENC1` and `DP_LINK_ENC2`: link encoder clock control and spare register fields.
- `DP_DPHY_SYM321` and `DP_DPHY_SYM322`: DP DPHY symbol controls and status, SAT update and VC rate controls, SAT virtual channel config/status, eDP config/ASSR seeds, ALPM timing/configuration, test-pattern configuration/seeds/custom payloads, error status, and symbol/cycle counters.
- `DP_STREAM_ENC2` and `DP_STREAM_ENC3`: stream encoder clock/input/audio mux controls plus clock-ramp-adjuster FIFO status/control fields.

Dependencies are implicit: these macros are intended to be consumed by AMDGPU/DCN register access helpers elsewhere, typically paired with register-address headers and field-setting macros that combine masks and shifts. The file itself has no visible dependency declarations in this chunk.

Integration role: this header is part of the low-level hardware ABI between the AMD display driver and DCN 4.2.0 registers. Driver code can use these constants to read-modify-write exact bitfields without hardcoding numeric masks at call sites. The repeated instance numbering indicates the same hardware block layout is replicated across multiple stream encoders, VPG/DME/APG blocks, link encoders, and DPHY blocks.

Risks:

- Values are hardware-contract constants; an incorrect mask or shift can silently program the wrong register bits.
- Many replicated blocks differ only by instance number, so copy/paste or generator errors are easy to miss.
- Some status/clear fields share control registers, so read-modify-write users must preserve unrelated bits and handle write-one-clear style fields carefully.
- `0xFFFFFFFFL`, high-bit masks such as `0x80000000L`, and `L` suffixes rely on C integer typing behavior; consumers should avoid sign-extension surprises when mixing with narrower or signed types.

Study notes: treat this as register schema, not driver behavior. The useful mental model is block-oriented: stream encoder feeds symbol encoder, link encoder/DPHY handle link transport, while APG/VPG/DME generate audio, generic sideband packets, and metadata. For review, compare repeated instance blocks for consistency and verify that masks match their shifts and expected field widths.
