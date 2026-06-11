## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_offset.h`

This chunk is the tail of a generated AMD DCN 3.1.2 ASIC register-offset header. It contains only preprocessor constants: `reg*` MMIO register offsets, matching `*_BASE_IDX` selector constants, and `ix*` indexed-register offsets. There are no functions, structs, includes, or executable logic visible. The final `#endif` is present, but the opening guard is outside this chunk.

Important symbol groups visible:

- DSC/DC performance blocks: `regDSCC2_*`, `regDSCCIF2_*`, `regDSC_TOP2_*`, `regDC_PERFMON21_*`, `regDC_PERFMON22_*`.
- HPO top and stream mapper: `regHPO_TOP_*`, `regDP_STREAM_MAPPER_CONTROL0..3`.
- HPO HDMI stream encoder audio/packet blocks: `regAFMT5_*`, `regDME5_*`, `regVPG5_*`.
- HPO DisplayPort stream encoders 0-3: `regDP_STREAM_ENC{0..3}_*`, `regAPG{0..3}_*`, `regDME{6..9}_*`, `regVPG{6..9}_*`.
- DP 32-symbol stream encoders 0-3: large repeated sets under `regDP_SYM32_ENC{0..3}_*`, covering MSA, pixel format, SDP/GSP controls, audio SDP, metadata packets, VBID, stream control, panel replay, CRC, memory power, and spare registers.
- DP link/PHY blocks: `regDP_LINK_ENC0_*`, `regDP_LINK_ENC1_*`, `regDP_DPHY_SYM320_*`, `regDP_DPHY_SYM321_*`.
- DCHVM block: `regDCHVM_*` for control, clock, memory, RIOMMU control/status.
- Legacy/indexed VGA blocks: `ixSEQ*`, `ixCRT*`, `ixGRA*`, `ixATTR*`.
- Azalia/HD-audio indexed blocks: `ixAZALIA_*`, `ixAUDIO_DESCRIPTOR*`, `ixSINK_DESCRIPTION*`, stream latency/fifo counters `ixAZF0STREAM{0..15}_*`, output endpoints `ixAZF0ENDPOINT{0..7}_*`, and input endpoints `ixAZF0INPUTENDPOINT{0..7}_*`.

Dependencies are implicit preprocessor dependencies only: consumers include this header to resolve symbolic register names to numeric offsets. The visible constants are hardware ABI-facing; changing a value or base index changes which register a driver reads/writes. The `*_BASE_IDX` values are mostly `2` for DC/display blocks and `3` for some HPO/AFMT/VPG blocks, so register-access helpers must preserve both the offset and base-index pairing.

Integration role: this file is a register map layer for AMDGPU display code. Higher-level driver code can use named symbols instead of hard-coded addresses for display compression, HPO DP/HDMI output, audio packet generation, DisplayPort PHY/link test/status, virtual memory control, VGA indexed registers, and Azalia audio endpoint state.

Risks and maintenance notes:

- This is generated-style data; manual edits are high risk because numeric constants are dense, repetitive, and hardware-specific.
- Repeated endpoint blocks are structurally similar but not safely interchangeable by text alone; endpoint number is embedded in the macro name while many offsets repeat.
- Some aliases are visible, e.g. `ixAZALIA_F2_CODEC_PIN_CONTROL_AUDIO_DESCRIPTOR` and `ixAZALIA_F2_CODEC_PIN_CONTROL_AUDIO_DESCRIPTOR_DATA` both map to `0x3776`; this may be intentional aliasing and should not be “deduplicated” casually.
- The chunk begins mid-file with a stray visible `2`, so earlier context may include the start of a macro or previous definition; do not analyze header-level structure from this chunk alone.
- Study this as a hardware register namespace: learn the prefix conventions first (`reg` direct MMIO, `ix` indexed register, `_BASE_IDX` base selector), then compare repeated encoder/endpoint blocks for instance numbering and offset spacing.
