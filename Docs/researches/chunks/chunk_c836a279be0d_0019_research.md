# Chunk Research: chunk_c836a279be0d_0019

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_sh_mask.h`
Line range: 44690-47086

## Scope

This chunk is a middle slice of the generated DCN 3.2.1 shift/mask register header. It contains C preprocessor constants only: `#define` symbols for bit shifts and masks used to encode or decode register fields. There are no functions, structs, enums, inline helpers, or executable statements.

The range starts inside the `DP_SYM32_ENC0_DP_SYM32_ENC_SDP_GSP_CONTROL14` field list, then covers the tail of `DP_SYM32_ENC0`, complete HPO stream encoder/APG/DME/VPG/SYM32 groups for encoder instances 1 and 2, most HPO stream encoder/APG/DME/VPG setup for instance 3, and ends inside `DP_SYM32_ENC3_DP_SYM32_ENC_SDP_GSP_CONTROL7`. The chunk contains 2,140 visible `#define` lines.

## APIs And Data Defined

- The public API is a set of macro constants named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- Shift macros encode the bit position of a hardware register field, for example `APG1_APG_CONTROL2__APG_ENABLE__SHIFT 0x0` or `DP_SYM32_ENC1_DP_SYM32_ENC_CONTROL__DP_SYM32_ENC_RESET_DONE__SHIFT 0x8`.
- Mask macros encode the field bit mask, for example `VPG7_VPG_GENERIC_PACKET_DATA__VPG_GENERIC_DATA_BYTE3_MASK 0xFF000000L` or `DP_STREAM_ENC1_DP_STREAM_ENC_CLOCK_CONTROL__DP_STREAM_ENC_CLOCK_ON_SYMCLK32_MASK 0x00010000L`.
- The visible groups are instance-numbered. APG instances are `APG1`, `APG2`, and `APG3`; DME instances are `DME7`, `DME8`, and `DME9`; VPG instances are `VPG7`, `VPG8`, and `VPG9`; SYM32 instances are `DP_SYM32_ENC0` through partial `DP_SYM32_ENC3`.

Major register families visible in this chunk:

- `DP_STREAM_ENC1`, `DP_STREAM_ENC2`, and `DP_STREAM_ENC3`: clock enable/status selection, pixel/audio input mux selection, clock-ramp-adjuster FIFO control/status, calibrated FIFO levels, and spare register fields.
- `APG1`, `APG2`, and `APG3`: audio packet generator reset/enable, DP audio stream ID, channel-count override, debug audio generation, packet source selection, audio CRC controls/results, audio/HBR/fifo status, output-active status, memory power fields, and spare fields.
- `DME7`, `DME8`, and `DME9`: metadata engine controls for HUBP requestor ID, engine enable, stream type, double-buffer pending/taken/disable state, missed-transmission status/clear bits, and DME memory power controls.
- `VPG7`, `VPG8`, and `VPG9`: generic packet indexed data access, frame-update and immediate-update bits for generic packets 0-14 plus their pending bits, lock/conflict status, memory power fields, ISRC indexed data access, and MPEG info packet byte fields.
- `DP_SYM32_ENC1` and `DP_SYM32_ENC2`: full symbol encoder control, pixel-to-symbol FIFO, video MSA and pixel-format double buffering, MSA data registers 0-8, hblank control, SDP generic-stream-packet controls 0-14, SDP/audio/metadata controls, MSA/VBID stream controls, panel replay, CRC, memory power, and spare fields.
- `DP_SYM32_ENC0`: the tail of the same SYM32 encoder schema after `SDP_GSP_CONTROL14`.
- `DP_SYM32_ENC3`: the beginning and middle of the same SYM32 encoder schema through part of `SDP_GSP_CONTROL7`.

## Control Flow

This chunk has no runtime control flow. It contributes compile-time constants that are consumed by AMD display register access helpers and register-table macros.

The typical consuming flow is:

1. A DCN 3.2.1 display implementation includes this generated `*_sh_mask.h` header together with the matching offset header.
2. Register helper macros token-paste a register and field name into the corresponding `__SHIFT` and `_MASK` symbols.
3. Read/modify/write helpers use the mask to isolate the field and the shift to place or extract the value.
4. The resulting MMIO operation programs HPO DP stream encoders, audio packet generators, metadata engines, video packet generators, or DP SYM32 encoders.

Although this chunk has no branches, bad constants here can redirect downstream control decisions: polling a reset-done, pending, overflow, CRC-done, or output-active bit with the wrong mask can make driver code wait incorrectly, skip required programming, or report false hardware state.

## State And Data Effects

- The macros themselves are immutable compile-time data and perform no reads or writes.
- Consumers use these constants to mutate hardware state for HPO DP stream output: clocks, muxes, FIFO state, audio packet generation, metadata transmission, generic packet update timing, DP symbol encoding, video stream enablement, audio mute, CRC capture, and memory power policy.
- Many fields represent hardware state rather than configuration, including `*_RESET_DONE`, `*_PENDING`, `*_STATUS`, `*_OUTPUT_ACTIVE`, `*_FIFO_ERROR`, `*_CRC_DONE`, `*_CRC_VALID`, `*_AUDIO_MUTE_STATUS`, and memory power state fields.
- Several fields are clear or trigger bits, such as APG audio CRC done clear, audio FIFO overflow clear, DME metadata taken/missed clear, VPG generic conflict clear, and GSP one-shot send/update bits. Consumers must preserve write-one/trigger semantics defined by hardware.
- The repeated `GSP_CONTROL0` through `GSP_CONTROL14` registers use a stable field layout: continuous video/idle transmission enables, one-shot trigger/position, double buffering, payload size, SOF reference, deadline-missed/pending/double-buffer-pending status, and a 16-bit transmission line number in the upper halfword.

## Dependencies

- This header depends on the matching generated DCN 3.2.1 offset header for register addresses. The shift/mask symbols in this chunk are not useful without the corresponding `mm...` register offsets.
- AMD display code commonly consumes these symbols through field-update helpers and register-list macros rather than spelling every mask directly.
- The register groups correspond to HPO DP stream encoder hardware blocks, APG audio packet generators, DME metadata engines, VPG video packet generators, and DP SYM32 encoders in the DCN 3.2.1 display pipeline.
- The numeric layout is generated from AMD ASIC register definitions. The generator/source database is not present in this chunk, so the header should be treated as an authoritative contract rather than hand-maintained logic.
- Neighboring chunks provide missing field definitions at both boundaries: earlier lines contain the beginning of `DP_SYM32_ENC0_DP_SYM32_ENC_SDP_GSP_CONTROL14`, and later lines contain the rest of `DP_SYM32_ENC3_DP_SYM32_ENC_SDP_GSP_CONTROL7` and following SYM32 encoder 3 registers.

## Risks And Invariants

- Exact numeric fidelity is the main invariant. A one-bit shift or mask error can make a register update touch the wrong hardware field.
- `__SHIFT` and `_MASK` pairs must stay synchronized. For example, a field shifted by `0x10` generally has a corresponding upper-halfword mask such as `0xFFFF0000L`; changing only one side corrupts field packing.
- Instance prefixes must not be mixed. APG1/APG2/APG3, DME7/DME8/DME9, VPG7/VPG8/VPG9, and DP_SYM32_ENC1/2/3 repeat similar layouts, so copy/paste or generator bugs can compile while programming the wrong block.
- Repeated generic packet fields intentionally map packet indexes 0-14 into low bits and pending status into bits 16-30. A validator must not flag the repetition as duplication without considering the indexed hardware pattern.
- The chunk is not independently complete. It starts after the first fields of one register and stops before the last fields of another, so local pair-count or register-completeness checks will produce false positives unless they account for chunk boundaries.
- Some fields are status or clear bits, not ordinary writable configuration bits. Treating `*_CLR`, `*_CLEAR`, `*_PENDING`, or `*_STATUS` fields as plain persistent settings can cause missed events or incorrect polling.
- The `L` suffix and 32-bit hexadecimal mask values are part of the generated C preprocessor API. Formatting changes that alter signedness or width assumptions could affect macro consumers.

## Unresolved Cross-Chunk References

- Lines before 44690 contain the start of `DP_SYM32_ENC0_DP_SYM32_ENC_SDP_GSP_CONTROL14`, so this chunk cannot fully document that register's shift/mask pair set.
- Lines after 47086 contain the remaining masks for `DP_SYM32_ENC3_DP_SYM32_ENC_SDP_GSP_CONTROL7`, then `GSP_CONTROL8` onward and the rest of the SYM32 encoder 3 block.
- The matching offset header is outside this chunk; absolute MMIO register addresses and base indexes cannot be verified here.
- Consumer code that maps these macros into register tables or performs MMIO updates is outside this chunk, so exact call sites and ordering requirements are inferred from naming and standard AMD display register-helper patterns.
- Hardware reset values, access permissions, write-one-to-clear behavior, and side effects are not encoded by the macro names or masks alone and require the ASIC register specification or consuming driver code.
