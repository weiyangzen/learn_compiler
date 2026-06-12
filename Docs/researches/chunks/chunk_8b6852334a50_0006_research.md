# Chunk Research: chunk_8b6852334a50_0006

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_offset.h`  
Line range: 12829-14596

## Scope

This chunk is the final portion of the generated DCN 3.2.1 register offset header. It contains only preprocessor constants and address-block comments: no functions, structs, executable code, or runtime initialization. The visible public API is a large set of symbolic register-offset macros for AMD display hardware blocks.

The range starts inside the `dce_dc_hpo_dp_stream_enc3_vpg_vpg_dispdec` block, covers the HPO DP stream/link/DPHY tail, then transitions into HDA/Azalia controller, stream, endpoint, and input endpoint register maps. It ends with the file's closing `#endif`.

## APIs And Register Contracts

- Lines 12829-12832 are the tail of the `VPG9` block for HPO DP stream encoder 3, defining `regVPG9_VPG_MPEG_INFO0` and `regVPG9_VPG_MPEG_INFO1` plus their `_BASE_IDX` macros. The block header and earlier VPG packet/status offsets are outside this chunk.
- `dce_dc_hpo_dp_sym32_enc3_dispdec` defines the third HPO DP 32-symbol stream encoder register set. The macros cover stream control, video FIFO, double-buffer controls, pixel format, MSA registers `VID_MSA0` through `VID_MSA8`, hblank control, generic SDP controls `SDP_GSP_CONTROL0` through `14`, audio SDP controls, metadata packet control, VBID/stream/panel replay controls, video CRC control/result/status, memory power control, and spare register. All visible direct `regDP_SYM32_ENC3_*` macros use `_BASE_IDX 2`.
- `dce_dc_hpo_dp_link_enc0_dispdec` and `dce_dc_hpo_dp_link_enc1_dispdec` each expose only `DP_LINK_ENC_CLOCK_CONTROL` and `DP_LINK_ENC_SPARE`, with `_BASE_IDX 2`.
- `dce_dc_hpo_dp_dphy_sym320_dispdec` and `dce_dc_hpo_dp_dphy_sym321_dispdec` define two repeated HPO DP DPHY/SYM32 blocks. Each covers DPHY control/status, SAT update, VC rate control registers `0` through `3`, SAT VC values and status registers, training-pattern configuration, PRBS seeds, square pulse, custom TP registers `0` through `10`, error status, symbol override, CRC config/status/count, and `_BASE_IDX 2`.
- `dce_dc_hda_azcontroller_azdec` defines direct Azalia controller offsets for CORB/RIRB pointers and controls, immediate command output/input/status, DMA position base addresses, and a wall-clock alias. Most of these use `_BASE_IDX 0`; the wall-clock alias uses `_BASE_IDX 1`.
- `dce_dc_hda_azendpoint_azdec`, `dce_dc_hda_azinputendpoint_azdec`, and `dce_dc_hda_azroot_azdec` define direct immediate-command data/index aliases at offset `0x0006` with `_BASE_IDX 0`.
- `dce_dc_hda_azstream0_azdec` through `dce_dc_hda_azstream7_azdec` define output stream descriptor registers. Each stream has control/status, link position, cyclic buffer length, last valid index, FIFO size/format, BDL lower/upper base address, and a link-position alias. The stream base-address comments step by `0x20`, while the generated macro values step through the HDA register window and aliases use `_BASE_IDX 1`.
- `vga_vgaseqind`, `vga_vgacrtind`, `vga_vgagrphind`, and `vga_vgaattrind` define indexed legacy VGA sequencer, CRT controller, graphics controller, and attribute-controller offsets. These use `ix...` names and small index values rather than direct `reg...` plus base-index pairs.
- `azendpoint_f2codecind`, `azinputendpoint_f2codecind`, and `azroot_f2codecind` define Azalia F2 codec indexed verb/register offsets for output endpoint, input endpoint, and root-function codec controls. These include converter format/stream/digital controls, pin widget/unsolicited/pin-sense/configuration controls, audio descriptors, channel allocation, multichannel controls, HBR, sink info, codec channel-status overrides, LPIB snapshots, and root function parameters.
- `azendpoint_descriptorind` and `azendpoint_sinkinfoind` provide secondary indexed tables for audio descriptors and sink information. Descriptor indices run `AUDIO_DESCRIPTOR0` through `13`; sink info includes manufacturer/product IDs, sink description length, port IDs, and `SINK_DESCRIPTION0` through `17`.
- `azf0controller_azinputcrc0resultind`, `azf0controller_azinputcrc1resultind`, `azf0controller_azcrc0resultind`, and `azf0controller_azcrc1resultind` define channel-indexed CRC result offsets for channels `0` through `7`.
- `azf0stream0_streamind` through `azf0stream15_streamind` define repeated F0 stream indexed latency/FIFO counters: FIFO size control, latency counter control, worst-case latency, cumulative latency, and cumulative request count. All stream blocks share the same `0x0000` through `0x0004` offset layout.
- `azf0endpoint0_endpointind` through `azf0endpoint7_endpointind` define repeated F0 output endpoint indexed offsets. Each endpoint maps the same converter, pin, audio descriptor, sink-info, multichannel, codec channel-status override, LPIB, coding/format-change, wireless display, remote keepalive, and audio interrupt-status offsets.
- `azf0inputendpoint0_inputendpointind` through `azf0inputendpoint7_inputendpointind` define repeated F0 input endpoint indexed offsets. Each input endpoint maps input converter controls at `0x0001` through `0x0006`, input pin parameters/controls, multichannel enable registers, HBR, channel allocation, hot-plug and unsolicited-response controls, configuration default, LPIB snapshots, input status, and infoframe at `0x0068`.

## Control Flow

There is no runtime control flow. Compilation behavior is limited to C preprocessor macro substitution and the final include-guard close. The direct `reg...` macros are intended to be combined with their `_BASE_IDX` value by AMD display register-list helpers. The indexed `ix...` macros are raw per-index register offsets and depend on caller-side indexed-register access paths.

Address-block and base-address comments are generated metadata for readers and tooling; they do not affect preprocessing.

## State And Invariants

- The chunk defines immutable constants only. It creates no mutable state, lock state, allocation, or initialization order.
- Direct DCN/HDA `reg...` macros appear in value/base-index pairs. Correct absolute register construction depends on external code adding the appropriate `ctx->dcn_reg_offsets[base_idx]` value, as shown by DCN321 resource helper macros elsewhere in the tree.
- HPO DP stream/link/DPHY direct registers in this range consistently use `_BASE_IDX 2`, while HDA controller/stream registers use `_BASE_IDX 0` for the main HDA window and `_BASE_IDX 1` for alias registers.
- Indexed `ix...` Azalia, VGA, endpoint, stream, descriptor, sink-info, and CRC macros do not have `_BASE_IDX` companions. Their small values are local indexes within an indirect register namespace, not globally unique MMIO offsets.
- Repeated endpoint and input endpoint blocks preserve suffix-to-offset invariants across endpoint numbers. For example, each output endpoint has `...HOT_PLUG_CONTROL` at `0x0054` and `...AUDIO_FORMAT_CHANGED_INT_STATUS` at `0x006e`; each input endpoint has `...CHANNEL_STREAM_ID` at `0x0003`, `...HOT_PLUG_CONTROL` at `0x0054`, and `...INFOFRAME` at `0x0068`.
- The final `#endif` closes the include guard opened earlier in `dcn_3_2_1_offset.h`.

## Dependencies

- The file is included by `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn321/dcn321_resource.c` together with `dcn_3_2_1_sh_mask.h`. That resource code provides register-list macros such as `SR`, `SR_ARR`, `SRI`, and `SRI_ARR` that combine offset macros with base indices.
- Field-level access depends on the companion generated shift/mask header, `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_sh_mask.h`. This chunk provides offsets only, not bit positions, masks, reset values, access permissions, or side-effect semantics.
- The HPO DP definitions are consumed by display stream encoder, link encoder, and DPHY-related code through DCN register structures initialized from generated offset names. The exact set used at runtime is outside this header.
- The Azalia/HDA definitions depend on AMD display audio infrastructure and HDA/codec command paths to select the correct direct or indexed address space before using these constants.
- Several Azalia enum meanings are represented in other generated headers, such as broader SoC enum headers. This offset chunk only binds symbolic names to numeric locations.

## Risks And Edge Cases

- The range starts mid-block at the `VPG9` MPEG info tail. A merged per-file report must recover the `VPG9` address block comment and preceding packet/status offsets from the prior chunk.
- The same offset values repeat heavily across endpoint, input endpoint, stream, CRC, descriptor, and VGA indexed namespaces. Treating the numeric offset alone as unique would be incorrect.
- Manual edits are high risk because macro names encode block number, endpoint number, register group, and register suffix. A typo in one digit can still compile while silently targeting the wrong generated register constant.
- The HDA controller section intentionally contains multiple symbolic names with the same direct offset, such as CORB/RIRB subregisters and immediate-command aliases. These are field/view aliases rather than duplicate definitions to collapse.
- Output endpoint and input endpoint layouts look similar but are not interchangeable. Output endpoints include audio descriptors, sink info, codec channel-status overrides, wireless display, remote keepalive, and audio interrupt status; input endpoints instead expose input status and infoframe-focused offsets.
- The generated `base address: 0x0` comments on indexed blocks can be misleading if read as absolute MMIO addresses. Correct access requires the selected indexed-register aperture or codec node context.
- Since this is generated hardware metadata, local C compilation will not validate that offsets match silicon documentation. Incorrect values can produce display/audio failures only on affected hardware paths.

## Unresolved Cross-Chunk References

- The beginning of the `dce_dc_hpo_dp_stream_enc3_vpg_vpg_dispdec` block is in the previous chunk, including its address-block comment and non-MPEG VPG offsets.
- The include guard opening, license/header material, and earlier DCN/HPO stream encoder blocks are outside this range.
- Bit-level definitions for all registers in this chunk are external to this offset header, primarily in the matching `dcn_3_2_1_sh_mask.h`.
- Runtime call sites and register-structure declarations that determine which of these generated constants are actively used are outside this chunk.
- There is no following source chunk for this file content visible after line 14596; this chunk closes the header.
