## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`

This chunk is a generated-style AMD DCN 3.2 register bitfield header. It defines `#define` constants for hardware register field shifts and masks, mainly for HPO DisplayPort stream encoders, 32-symbol encoders, audio packet generators, metadata engines, and video packet generators. The visible content is data-only C preprocessor configuration: no functions, structs, or executable logic.

Important symbol families:

- `DP_STREAM_ENC{1,2,3}_...`: stream encoder controls for clock enable/status, pixel/audio mux source selection, FIFO reset/status, FIFO calibration levels, and spare register masks.
- `APG{1,2,3}_...`: audio packet generator reset, enable, stream ID, channel count override, debug audio generation, packet source selection, audio CRC, FIFO overflow status, output active status, and memory power control.
- `DME{7,8,9}_...`: metadata engine control and memory power fields, including HUBP requestor ID, enable, stream type, double-buffer pending/taken flags, clear bits, disable, missed-transmission status, and memory power state.
- `VPG{7,8,9}_...`: video packet generator generic packet byte access, frame/immediate update controls for generic packets `0..14`, pending bits, generic lock/conflict status, memory power, ISRC data, and MPEG info packet fields.
- `DP_SYM32_ENC{1,2,3}_...`: DisplayPort 32-symbol encoder controls for enable/reset, video FIFO, MSA double buffering, pixel format, MSA data words, horizontal blanking, sideband/generic secondary data packet controls, audio SDP, metadata packets, VBID, stream enable/status, panel replay, CRC, and memory power.

The shift/mask pairs are meant to be consumed by AMDGPU/DC register access helpers that set or read fields in memory-mapped display registers. Naming encodes block instance and register/field path, for example `DP_SYM32_ENC1_DP_SYM32_ENC_SDP_GSP_CONTROL0__GSP_PAYLOAD_SIZE_MASK`. The repeated instance pattern suggests the same hardware register layout is duplicated across multiple display stream pipes.

Dependencies are implicit: this header depends on C preprocessor inclusion and on external register-address definitions from neighboring `asic_reg` headers. The values here are ABI/hardware-contract relevant because masks and shifts must match the GPU register specification exactly.

Integration role: this file is a low-level binding layer between AMD display driver code and DCN 3.2 hardware. Higher-level display, DP, audio, HDR/metadata, panel replay, and CRC code can use these constants to compose register writes without hardcoding bit positions.

Risks:

- Any incorrect mask or shift can silently program the wrong hardware field.
- Many blocks are near-identical across instances; copy/paste or generator errors may be hard to detect by review.
- Status and clear bits share nearby names, such as `*_DONE`, `*_DONE_CLEAR`, `*_MISSED`, and `*_MISSED_CLR`; write paths must distinguish read-only status from write-to-clear fields.
- Repeated `GSP_CONTROL0..14` fields create a broad surface for off-by-one packet-index mistakes.
- The chunk begins and ends mid-file, so include guards, includes, address macros, and later definitions are not visible here.

Study notes: read these macros as a hardware register map, not as algorithmic code. The most useful pattern is `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD_MASK`; callers usually shift a value by the shift constant and apply the mask when updating a register field. Use the address block comments to understand which display pipeline instance owns each macro group.
