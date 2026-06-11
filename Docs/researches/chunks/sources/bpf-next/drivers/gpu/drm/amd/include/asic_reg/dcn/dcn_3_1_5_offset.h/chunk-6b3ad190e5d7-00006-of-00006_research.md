## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_offset.h`

Partial view of a generated-style AMD DCN 3.1.5 register offset header. This chunk contains only preprocessor constants: register address offsets and matching `_BASE_IDX` values for display/audio hardware blocks. There is no executable code, structs, functions, or inline logic visible.

Purpose: provide symbolic names for MMIO/register access in AMDGPU display code. Macros such as `regDP_STREAM_ENC0_DP_STREAM_ENC_CLOCK_CONTROL`, `regDP_SYM32_ENC0_DP_SYM32_ENC_VID_MSA0`, `regAZSTREAM0_OUTPUT_STREAM_DESCRIPTOR_CONTROL_AND_STATUS`, and `ixAZALIA_F2_CODEC_*` map hardware register names to numeric offsets or indexed-register IDs.

Important symbol groups:
- HPO DisplayPort stream encoders `DP_STREAM_ENC0` through `DP_STREAM_ENC3`, each with clock, input mux, audio, FIFO status, and spare registers.
- APG audio packet generators `APG0` through `APG3`, including control, packet, audio CRC, status, memory power, and spare registers.
- DME blocks `DME6` through `DME9`, with control and memory-control registers.
- VPG blocks `VPG6` through `VPG9`, plus preceding `VPG5` tail, for generic packets, ISRC data, MPEG info, status, and memory power.
- DP `SYM32` encoders `DP_SYM32_ENC0` through `ENC3`, covering video MSA, pixel format, SDP/GSP controls, metadata packet control, VBID, panel replay, CRC, memory power, and spare registers.
- DP link/DPHY blocks for link encoders and `DP_DPHY_SYM320/321`, including virtual-channel rate controls, SAT state, test pattern configuration, PRBS seeds, custom test symbols, error status, symbol override, and CRC registers.
- HDA/Azalia controller, endpoint, stream, codec, sink-info, CRC, and endpoint-index registers.
- Legacy VGA indexed register constants for sequencer, CRT, graphics, and attribute blocks.

Configuration pattern: each MMIO-style `reg...` macro is paired with a `reg..._BASE_IDX` macro. Values in this chunk mainly use base index `2` for DC/HPO display blocks and `3` for HDA/Azalia MMIO blocks. Indexed register names use `ix...` and do not have `_BASE_IDX` pairs in this visible section.

Dependencies: consumers depend on exact macro spelling and numeric values. The file likely pairs with separate mask/shift headers or register-access helpers, but those are not visible here. No includes are visible in this chunk; the chunk ends with `#endif`, so include guards exist outside the provided range.

Integration role: this is ABI/binary-tooling-relevant hardware interface data. Driver code can use these constants to program DCN display pipelines, HPO DP stream/link encoders, audio packet generation, Azalia HDMI/DP audio, and legacy VGA/codec indexed spaces without hard-coded numeric literals.

Risks:
- Offsets are hardware-contract values; accidental edits can silently break display, audio, link training, CRC diagnostics, or power-management behavior.
- Some register names intentionally alias the same offset, for example HDA fields sharing `0x4b7012`, `0x4b7013`, `0x4b7018`, or stream FIFO/format sharing one address. Treat these as field-level aliases, not duplicate-definition bugs.
- Repeated endpoint blocks `AZF0ENDPOINT0` through `7` and input endpoint blocks `0` through `7` are highly regular; copy/paste or generation drift would be easy to miss.
- The first visible comment appears truncated or malformed as `dressBlock: ...`, likely because this is a chunk boundary, so do not judge file formatting from that line alone.

Study notes: read this file as a register map, not as logic. The prefix indicates access domain: `reg` for direct register offsets and `ix` for indexed register IDs. The suffix `_BASE_IDX` selects the register base aperture/table used by AMDGPU register access macros. For behavior, search consumers of a specific macro name rather than this header; this file only names addresses.
