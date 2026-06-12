# Chunk Research: chunk_b3deacb55e6b_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_offset.h`
Line range: 1-2954

## Scope

This chunk is the opening segment of the generated DCN 4.2.0 register offset header. It establishes the include guard `_dcn_4_2_0_OFFSET_HEADER`, then exports preprocessor constants for AMD display hardware register offsets and indirect-index register IDs. Within this range there are 2,285 `#define` entries: 1,888 `ix...` indirect-index constants, 396 `reg...` MMIO register offset constants, and 198 `_BASE_IDX` constants paired with `reg...` offsets.

## APIs and Exports

The public API is entirely macro-based. There are no C functions, structs, enums, or runtime symbols. Consumers include this file and refer to symbolic register names through helper macros such as `SR(reg)`, `REG_OFFSET_EXP(reg)`, and field helpers from the matching `dcn_4_2_0_sh_mask.h` header.

The chunk begins with HDA/Azalia controller MMIO offsets under `dce_dc_hda_azcontroller_azdec`, including CORB/RIRB command ring pointers, immediate command/response interfaces, DMA position base address registers, and a wall-clock alias. These `regAZCONTROLLER0_*` definitions include `_BASE_IDX` values; most early Azalia controller registers use base index `0`, while `regAZCONTROLLER0_WALL_CLOCK_COUNTER_ALIAS` uses base index `1`.

Most of lines 53-2444 are `ix...` constants for indirect address spaces. Visible groups include performance monitor debug registers, MCIF writeback debug, DCHUBBUB key status debug, ODM0-ODM3 debug, RBBMIF/IHC/DMU/DCPG debug buses, DP/DIG debug blocks for instances 0-4, DIO/APG/DCOH debug, DP AUX debug for instances 0-4, HPD0-HPD4 debug, HPO, HDMI FRL/link/stream encoder debug, DP stream/symbol encoder debug, DP link encoder and DPHY symbol debug buses, Azalia sink/CRC/stream/endpoint/input-endpoint indirect registers, DSCC/DSC debug, and DPIA port/main-link/AUX debug blocks.

Lines 2445-2466 add small `reg...` address blocks for Azalia endpoint, input endpoint, and root immediate-command interface data/index registers.

Lines 2469-2627 define output stream descriptor MMIO offsets for `AZSTREAM0` through `AZSTREAM7`. Each instance has control/status, link-position, cyclic-buffer length, last-valid index, FIFO size, format, BDL pointer lower/upper address, and link-position alias definitions. The base-address comments step by `0x20`, while the emitted offsets step by register slots (`0x000e` through `0x004d`) and aliases use the `0x0761` to `0x0799` range with base index `1`.

Lines 2645-2844 define DCCG display clock generation offsets. These cover PHY PLL pixel-clock resync controls, DP/DSC/DPP DTO parameters, clock-gating controls, time-base dividers, pixel-rate controls for OTG0-OTG3, DP DTO phase/modulo values, DCCG status/control registers, SYMCLK enable/PSP controls, audio DTO source/phase/module registers, VSYNC latch/counter registers, and HDMI/DPIA clock controls. This block mixes base index `1` and base index `2`: most DCCG display-decoder offsets use `1`, while HDMI character/stream clock and DPIA clock controls in the same address block use `2`.

Lines 2847-2850 define `regDENTIST_DISPCLK_CNTL` in the DCCG DFS address block with base index `1`.

Lines 2853-2954 begin Azalia F2 codec indirect-node constants. The visible root, endpoint, and input-endpoint codec constants encode HDA verb-like indices for vendor/device ID, revision, power/reset, converter format/channel/digital controls, pin sense/configuration defaults, speaker/channel allocation, ACP/audio descriptor data, multichannel enable/mode, LPIB snapshot/status, coding type, format changed, wireless display identification, and remote keepalive. The chunk ends at `ixAZALIA_F2_CODEC_INPUT_PIN_CONTROL_MULTICHANNEL6_ENABLE`, so the `azinputendpoint_f2codecind` block may continue in the next chunk.

## Control Flow

There is no executable control flow beyond C preprocessor inclusion. The include guard prevents duplicate macro definitions in a translation unit. Address-block comments provide grouping but do not affect compilation.

Runtime register access is implemented by downstream display code. For example, DCN 4.2 clock-manager and DMUB code include this header and compute physical offsets as `BASE(reg..._BASE_IDX) + reg...`; IRQ, GPIO, resource, and clock-manager modules also include it together with the matching mask/shift header. This means the observable control-flow dependency is inverted: this header is passive metadata, while consumer macros decide when and how offsets are read or written.

## State and Data Model

The chunk models hardware state as immutable numeric constants:

- `reg...` values are register offsets within a base segment selected by the paired `reg..._BASE_IDX`.
- `_BASE_IDX` values select a DCN base segment table entry used by register access helpers.
- `ix...` values are indirect-register IDs or codec/index-space addresses; they generally do not have `_BASE_IDX` companions in this chunk.
- Repeated instance blocks encode hardware replication in names rather than arrays, for example `DP0` through `DP4`, `DIG0` through `DIG4`, `AZF0STREAM0` through `AZF0STREAM15`, `AZF0ENDPOINT0` through `AZF0ENDPOINT7`, `AZF0INPUTENDPOINT0` through `AZF0INPUTENDPOINT7`, `DPIA_PORT0` through `DPIA_PORT5`, and `DPIA_PORT_AUX0` through `DPIA_PORT_AUX5`.

Some macros intentionally share the same numeric offset because different fields or aliases reside in the same register slot. Examples visible in this chunk include CORB read/write pointer at `0x0000`, CORB control/status/size at `0x0001`, Azalia immediate command data/index at `0x0006`, stream descriptor FIFO size and format at the same offset per stream, and `ixAZALIA_F2_CODEC_PIN_CONTROL_AUDIO_DESCRIPTOR` plus `_DATA` both at `0x3776`.

## Dependencies

Primary dependencies are outside this header:

- The generated mask/shift companion `dcn_4_2_0_sh_mask.h` supplies field masks and shifts for the same symbolic register names.
- DCN 4.2 display code defines `BASE(...)` mappings or base segment constants before using `reg..._BASE_IDX`; examples in this tree include `dmub_dcn42.c`, `dcn42_clk_mgr.c`, `irq_service_dcn42.c`, GPIO, and resource code.
- Higher-level register-list macros in DCN 4.2 resource, DCCG, clock, audio, DMUB, GPIO, and IRQ modules select subsets of these offsets for typed register tables.
- Hardware-generation scripts or upstream register databases are an implied dependency; this file is not hand-authored logic and must stay synchronized with ASIC metadata.

## Risks

Incorrect numeric offsets or `_BASE_IDX` values can silently redirect MMIO access to the wrong base segment or wrong register. This is especially risky for DCCG clock, reset, DTO, and audio DTO registers because downstream code writes them during display bring-up and audio timing configuration.

The repeated instance blocks are mechanically similar but not always full-count symmetric. This chunk exposes DP/DIG instances 0-4, HPD0-HPD4, DP stream encoder instances 0-3, DPHY/link encoder instances 0-3, Azalia streams 0-15, Azalia endpoints 0-7, input endpoints 0-7, and DPIA ports 0-5. Consumers must not infer a universal instance count from one family.

Shared offsets under different names are expected for packed registers and aliases. Automated duplicate-value checks could produce false positives unless they understand hardware aliasing.

The chunk boundary cuts through an address block: `azinputendpoint_f2codecind` starts at line 2935 and continues past line 2954. Any whole-block analysis or merged report must reconcile the remainder from the next chunk.

Because this is a generated header, manual edits are fragile. Local fixes should generally be made in the register-generation source or validated against the ASIC register specification before being accepted.

## Unresolved Cross-Chunk References

The include guard opened in this chunk is not closed within lines 1-2954; the closing `#endif` is expected in a later chunk.

The `azinputendpoint_f2codecind` block is incomplete at this chunk boundary and likely continues with more input-pin or input-endpoint codec indices.

Many `reg...` names referenced by DCN 4.2 register-list macros are outside this range. A complete per-file report must merge later chunks to cover the remaining DCN display, DMCUB, interrupt, GPIO, timing, HUBP/DPP, stream encoder, DSC, and related register blocks.

Field-level meanings are intentionally not present here. They must be resolved from `dcn_4_2_0_sh_mask.h` and from the consumer code that pairs offsets with masks and shifts.
