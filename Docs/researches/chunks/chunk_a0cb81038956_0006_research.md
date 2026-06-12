# Chunk Research: chunk_a0cb81038956_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_offset.h`
Line range: 12828-15195

## Scope

This chunk is the final slice of the generated DCN 3.1.5 register-offset header. It continues from a prior HPO HDMI VPG5 block, then defines the HPO DisplayPort stream/link/PHY register map, DCHVM registers, HDA/Azalia controller and stream registers, VGA/Azalia indexed-register constants, and closes the `_dcn_3_1_5_OFFSET_HEADER` include guard at line 15195.

The content is data-only C preprocessor API: no functions, structs, enums, inline helpers, or executable statements appear in this range. The visible register constants use two conventions:

- `reg...` constants for direct MMIO offsets, generally paired with `reg..._BASE_IDX`.
- `ix...` constants for indexed-register offsets, generally not paired with `BASE_IDX` because an index/data access path supplies the containing register window.

This chunk contains 2,037 `#define` lines. Of those, 968 are `reg...` direct-register definitions and 1,069 are `ix...` indexed-register definitions. There are 484 visible `*_BASE_IDX` macros: 378 use base index `2` for display-core/HPO/DCHVM blocks and 106 use base index `3` for HDA/Azalia direct MMIO blocks.

## APIs And Data Defined

The exported API is a large set of symbolic register-offset macros consumed by AMD display and DMUB code through generated register-list/token-pasting macros.

Major direct-register families visible in this chunk:

- Tail of `regVPG5_*` from the previous chunk: generic packet data/status, GSP update controls, memory power, ISRC, and MPEG info registers at offsets `0x0932` through `0x093a` with base index `3`.
- HPO DP stream encoder instances 0-3: `regDP_STREAM_ENC{0..3}_DP_STREAM_ENC_*` clock control, input mux, audio control, clock-ramp FIFO status/control, and spare registers.
- APG instances 0-3: `regAPG{0..3}_APG_*` control, debug generator, packet control, audio CRC control/result, status, memory power, and spare registers.
- DME instances 6-9: `regDME{6..9}_DME_CONTROL` and `regDME{6..9}_DME_MEMORY_CONTROL`.
- VPG instances 6-9: `regVPG{6..9}_VPG_*` generic packet, GSP update, status, memory power, ISRC, and MPEG info registers.
- DP 32-symbol stream encoder instances 0-3: `regDP_SYM32_ENC{0..3}_DP_SYM32_ENC_*` controls for video FIFO, MSA, pixel format, hblank, GSP sideband packet controls, audio SDP, metadata packet control, VBID, panel replay, video CRC, memory power, and spare registers.
- HPO DP link/PHY blocks: `regDP_LINK_ENC{0..1}_*` and `regDP_DPHY_SYM32{0..1}_*` for link encoder clock/spare registers, DPHY status/control, SAT/VC rate controls, training-pattern PRBS/custom patterns, error status, symbol override, and CRC status/count registers.
- DCHVM: `regDCHVM_CTRL0`, `regDCHVM_CTRL1`, `regDCHVM_CLK_CTRL`, `regDCHVM_MEM_CTRL`, `regDCHVM_RIOMMU_CTRL0`, and `regDCHVM_RIOMMU_STAT0`.
- HDA/Azalia direct MMIO: CORB/RIRB command and response ring registers, immediate command/response interfaces, DMA position base registers, Azalia endpoint/root immediate command aliases, and `regAZSTREAM{0..7}_OUTPUT_STREAM_DESCRIPTOR_*` registers.

Major indexed-register families visible in this chunk:

- VGA indexed spaces: `ixSEQ*`, `ixCRTC*`, `ixGRPH*`, and `ixATTR*` constants for sequencer, CRT controller, graphics, and attribute indexed registers.
- Generic Azalia endpoint codec registers: `ixAZALIA_F0_CODEC_*`, descriptor registers such as `ixAUDIO_DESCRIPTOR*`, sink info registers such as `ixSINK_DESCRIPTION*`, input CRC and CRC result register groups, input endpoint codec controls, and root codec controls.
- Azalia stream indexed blocks 0-15: `ixAZF0STREAM{0..15}_AZALIA_FIFO_SIZE_CONTROL`, latency counter control, worst-case latency, cumulative latency, and cumulative request counters.
- Azalia output endpoint indexed blocks 0-7: `ixAZF0ENDPOINT{0..7}_AZALIA_F0_CODEC_*` converter, pin, audio descriptor, sink info, hotplug, LPIB, format-change, wireless-display, remote-keepalive, and audio status/interrupt registers.
- Azalia input endpoint indexed blocks 0-7: `ixAZF0INPUTENDPOINT{0..7}_AZALIA_F0_CODEC_INPUT_*` converter, input pin, unsolicited response, input pin sense, multichannel, HBR, channel allocation, hotplug, configuration default, LPIB, input status, and infoframe registers.

Several macro names intentionally share the same numeric offset where hardware exposes multiple named fields through one register address. Examples include CORB read/write pointer aliases, CORB control/status/size at `0x4b7013`, RIRB write pointer/interrupt count at `0x4b7016`, RIRB control/status/size at `0x4b7017`, stream FIFO size/format pairs, and immediate command interface data/index aliases.

## Control Flow

There is no runtime control flow in this chunk. It affects execution only through compile-time constants used by register access code.

The normal consuming flow is:

1. A DCN 3.1.5 implementation file includes this header and the matching `dcn_3_1_5_sh_mask.h`.
2. Register-list macros paste symbolic register names into `reg<name>`/`reg<name>_BASE_IDX` or use `ix<name>` for indexed spaces.
3. Direct MMIO helpers combine `reg...` offsets with the selected base segment from `*_BASE_IDX`.
4. Indexed-register helpers write an index register and read or write the data register using the `ix...` value.

For the visible families, this indirectly drives HPO DP stream programming, sideband/audio packet generation, link training/test pattern setup, DCHVM/RIOMMU state, HDA command rings, Azalia stream descriptors, endpoint codec state, and VGA/Azalia indexed accesses.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. Its constants represent hardware address metadata.

State affected by consumers includes:

- HPO DP stream encoder state: input muxing, audio enable/control, MSA fields, VBID, stream enable, panel replay, sideband packet controls, and CRC capture.
- Packet/audio generator state: APG, VPG, DME, ISRC/MPEG info, GSP frame/immediate update controls, and memory-power controls.
- Link/PHY state: DP link encoder clock control, DPHY VC/SAT rate state, training pattern data, symbol override, error status, and CRC diagnostics.
- DCHVM and RIOMMU state for display virtualization or memory isolation paths.
- HDA/Azalia controller state: CORB/RIRB DMA rings, immediate command/response flow, DMA position base, stream descriptor buffers, stream formats, LPIB tracking, and endpoint codec controls.
- VGA/Azalia indexed state behind index/data register windows.

For direct MMIO definitions, the `*_BASE_IDX` value is part of the address contract. An otherwise correct offset paired with base index `2` instead of `3`, or vice versa, can target a different register aperture.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn315.c` includes `dcn/dcn_3_1_5_offset.h` together with `dcn/dcn_3_1_5_sh_mask.h` to build DCN315 DMUB register tables.
- `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn315/irq_service_dcn315.c` includes this offset header and the matching mask header for DCN315 interrupt register definitions.
- The matching field mask/shift definitions live in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_sh_mask.h`; this chunk cannot describe bit-level semantics by itself.
- Absolute direct-register addresses depend on AMD display base-address macros or structures used by generated register tables. This header provides offsets and base segment indexes, not the final mapped virtual address.
- Indexed `ix...` macros depend on indexed-access helpers and the correct endpoint/stream selector state. The numeric `ix` offset alone is not enough to identify an absolute MMIO address.
- Neighbor ASIC headers, especially other `dcn_3_1_*_offset.h` variants, likely share generated naming patterns but remain separate hardware contracts.

## Risks And Invariants

- Register-map fidelity is the central invariant. Editing a numeric offset or `BASE_IDX` can silently redirect MMIO to the wrong display or audio register.
- Macro names are part of the API. Token-pasting consumers require exact prefixes, instance numbers, and suffix spelling.
- The first lines are a continuation of the VPG5 block whose `addressBlock` comment and first macros are outside this range. Chunk-local validation must not infer that VPG5 is fully represented here.
- Direct and indexed namespaces differ. Treating `ix...` constants as direct `reg...` offsets, or expecting `ix..._BASE_IDX` pairs, would be wrong.
- Duplicate numeric offsets are often intentional aliases for packed registers or index/data views. Duplicate-value checks need block-specific awareness.
- HPO stream, APG, DME, VPG, and DP_SYM32 blocks are repeated instance patterns. Copy/paste or generator mistakes that keep the right shape but wrong instance number or stride would compile and still program the wrong block.
- Base index split is important: display/HPO/DCHVM direct blocks use base index `2`, while Azalia direct MMIO blocks in this chunk use base index `3`.
- Endpoint indexed blocks 0-7 and stream indexed blocks 0-15 have highly regular definitions. A missing or shifted register in one instance can be hard to spot manually because most surrounding lines still look correct.
- The chunk closes the include guard. Any later generated content would be excluded unless inserted before line 15195.

## Unresolved Cross-Chunk References

- Lines before 12828 contain the start of the VPG5 block, including its address-block comment and earlier `regVPG5_VPG_GENERIC_PACKET_ACCESS_CTRL` macro pair.
- The opening license and include guard are in earlier chunks; this range only sees the final `#endif`.
- Field-level meanings, masks, and shifts are in `dcn_3_1_5_sh_mask.h`, outside this chunk.
- The code that instantiates register tables and performs MMIO/indexed reads and writes is outside this chunk, mainly in DCN315 DMUB, IRQ, display resource, stream encoder, link encoder, audio, and low-level register helper code.
- The generated source database for DCN 3.1.5 register offsets is not visible here, so gaps in numeric offsets, aliasing, and block ordering can be reported but not independently justified from this chunk alone.
