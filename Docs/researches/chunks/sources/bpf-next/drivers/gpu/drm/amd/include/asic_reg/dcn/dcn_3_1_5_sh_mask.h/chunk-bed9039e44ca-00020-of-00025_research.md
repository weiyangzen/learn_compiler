## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_sh_mask.h`

This chunk is a generated AMD DCN 3.1.5 register bitfield header. It defines `*_SHIFT` and `*_MASK` macros for display hardware blocks, primarily HPO DisplayPort stream encoder instances and their related APG, DME, VPG, and `DP_SYM32_ENC` sub-blocks. It contains no functions or runtime logic; its role is to provide ABI-like symbolic constants used by driver code when packing, unpacking, and updating memory-mapped register fields.

Important visible symbol groups include:

- `APG0`, `APG1`, `APG2`: audio packet generator control/status, debug audio generation, packet source selection, audio CRC control/result, FIFO overflow status, output-active status, memory power, and spare fields.
- `DME6`, `DME7`, `DME8`: metadata engine controls for enablement, stream type, double-buffer pending/taken/clear/disable status, missed-transmission status, and memory power state.
- `VPG6`, `VPG7`, `VPG8`: generic packet access/data, generic packet frame/immediate update controls for slots `0..14`, generic lock/conflict status, memory power, ISRC packet data, and MPEG info fields.
- `DP_STREAM_ENC1`, `DP_STREAM_ENC2`: stream encoder clock enables/status across display/SOC/DP stream/symbol clocks, pixel/audio input mux selection, clock-ramp-adjuster FIFO controls and calibration/status.
- `DP_SYM32_ENC0`, `DP_SYM32_ENC1`, `DP_SYM32_ENC2`: symbol encoder enable/reset, video FIFO control, MSA double-buffering, pixel format fields, MSA data registers, HBLANK symbol width, GSP SDP controls for slots `0..14`, SDP/audio/metadata packet controls, VBID/stream/panel replay controls, CRC controls/results/status, memory power, and spare fields.

Dependencies are implicit: consumers need companion register address headers and AMDGPU/DCN register access helpers that apply these masks/shifts. The macros are intended to pair with register read-modify-write helpers, not to stand alone. The repeated instance numbering shows integration with multiple HPO DP stream encoder pipelines: stream encoder instance `1` uses APG1/DME7/VPG7/DP_SYM32_ENC1, and stream encoder instance `2` uses APG2/DME8/VPG8/DP_SYM32_ENC2. The chunk also contains the tail of instance `0` definitions.

Risks and pitfalls:

- The chunk starts mid-definition (`HIFT 0x0`) and ends mid-`#define`, so this is only a partial view and cannot prove file completeness or include guards.
- These constants are hardware-contract values. Any wrong mask, shift, or instance mapping can silently corrupt unrelated register bits.
- Many repeated `GSP_CONTROL0..14` definitions share identical bit layouts; copy/paste or generated-data drift across instances would be hard to catch by inspection.
- Several status/clear fields are adjacent, such as `*_MISSED` and `*_MISSED_CLR`, `*_DONE` and `*_DONE_CLEAR`; driver users must distinguish read-only status from write-one-clear style fields based on hardware docs or calling code.
- Wide masks such as `0xFFFF0000L`, `0xFFFFFFFFL`, and high-bit masks like `0x80000000L` rely on correct unsigned handling in consuming code.

Study notes: read these macros by block, then by instance. The naming convention is `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`; masks already include the shifted bit position. The most useful pattern to recognize is the repeated display-packet pipeline: VPG prepares packet payload/update state, DME handles metadata, APG handles audio packets, and `DP_SYM32_ENC*` controls symbol-stream video/SDP/audio/metadata emission.
