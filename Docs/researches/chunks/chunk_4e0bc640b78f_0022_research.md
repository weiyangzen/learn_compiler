# Chunk Research: chunk_4e0bc640b78f_0022

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_sh_mask.h`
Line range: 52175-55372

## Scope

This chunk is a generated-style slice of the DCN 3.1.5 shift/mask register header. It exports preprocessor constants that describe bit positions and masks for display debug, DMCU/RBBMIF/IHC, DisplayPort/DIG/AUX debug, HDMI/DP stream encoder debug, and Azalia/HD-audio codec register fields. There are no functions, structs, enums, storage objects, or executable statements in this range.

The visible range contains 1,983 `#define` lines: 1,447 `__SHIFT` constants and 536 `_MASK` constants across 100 visible `addressBlock` markers. The chunk starts mid-block in `fmt1_fmtdebugind`, covers complete FMT2/FMT3, OPP, ODM, DMCU, RBBMIF, DP/DIG/AUX, DIO/HPO/HDMI/DP stream encoder, and Azalia endpoint/controller/root/stream blocks, and ends inside `azf0endpoint0_endpointind`.

## APIs And Data Defined

The API surface is the generated macro convention:

- `<REGISTER>__<FIELD>__SHIFT` gives the field bit offset inside a register value.
- `<REGISTER>__<FIELD>_MASK` gives the field mask when the field is not represented only by a shift constant.
- Address block comments group macros by indirect debug or register-map region, but they do not create C symbols.

Major macro families in this chunk:

- FMT/OPP/ODM display debug fields: tail of `FMT1_FMT_DEBUG4` through `FMT1_FMT_DEBUG11`, complete `FMT2` and `FMT3` debug IDs/data registers, `OPPBUF0` through `OPPBUF3`, `OPP_PIPE0` through `OPP_PIPE3`, `OPP_TOP` DSCRMIF debug outputs, and `ODM0` through `ODM3` input debug registers. Most of these expose a single field at shift `0x0`.
- DMCU debug fields: `DMCU_DEBUG_00` through `DMCU_DEBUG_3C` and `DMCU_DEBUG_CONSTANT` cover uC reset/interrupt pins, ABM interrupt paths, internal/MBUS/RBBM interfaces, ERAM/IRAM/SFR memory debug, request-state fields, last-address/data snapshots, uC register state, scratch registers, and debug constants.
- RBBMIF/IHC/DMU/DC power-gating debug: `RBBMIF_DEBUG_0` through `RBBMIF_DEBUG_50`, `IHC_CLIENT_DEBUG_A` through `E`, `DMU_MISC_DEBUG_*`, and `DCPG_CONTROL_DEBUG_BUS*`.
- DP/DIG link debug instances: repeated `DP0` through `DP4` main debug registers, `DP0` through `DP4` front-end debug registers, and `DIG0` through `DIG4` AFMT/VPG debug fields.
- DP AUX and DIO debug: `DP_AUX0` through `DP_AUX4` debug buses A-Q plus `I2C_DEBUG_BUS`, DIO RBBMIF debug buses for DIGA-DIGE, DIGA-DIGE DME debug, and HPD pair debug fields.
- HDMI/DP stream encoder debug: HPO top, HDMI link/FRL debug IDs, HDMI stream encoder HDMI-stream-clock and display-clock debug registers, DP stream encoder debug IDs for encoders 0-3 across dispclk, dpstreamclk, and symclk32 domains, DP sym32 encoder debug IDs, DP link encoder debug buses for link encoders 0-1, and DP DPHY sym32 debug buses 0-18 for two PHY instances.
- APG/DCIO/Azalia blocks: APG socclk/encclk debug, a DCIO debug ID placeholder, Azalia F2 output endpoint codec controls, descriptor and sink-info windows, input/output CRC result registers, Azalia F2 input endpoint codec controls, Azalia F2 root/function controls, Azalia stream instances 0-15, and the beginning of Azalia F0 endpoint0 converter-pin fields.

The Azalia fields are the densest non-debug API surface. They define audio format fields such as channel count, sample size/rate/divisor/multiple, stream type, channel and stream IDs, digital-converter status/control bits, stripe/ramp/GTC embedding controls, audio widget capabilities, supported size/rates, stream formats, pin sense and configuration defaults, speaker/channel allocation, audio descriptors, multichannel enable/mute/channel IDs, IEC 60958 channel-status override bytes, LPIB snapshots, HBR, keepalive, codec root IDs, power-state fields, codec reset, and per-stream FIFO/latency counters.

## Control Flow

There is no runtime control flow and no preprocessor branching in this chunk. The only flow is the generated declaration order:

1. Finish the already-open FMT1 debug block, then define FMT2 and FMT3 debug fields.
2. Define OPP buffer, OPP pipe, OPP top, and ODM debug field macros.
3. Define a large DMCU debug field map followed by RBBMIF, IHC, DMU, and DCPG debug maps.
4. Repeat DP/DIG debug maps for display instances and DP AUX channels.
5. Define DIO, HPO, HDMI, DP stream/link/PHY, APG, and DCIO debug field macros.
6. Define Azalia F2 output endpoint, descriptor/sink-info, CRC, input endpoint, root/function, and stream field macros.
7. Enter the next Azalia F0 endpoint0 block and stop inside its audio widget capability field list.

Runtime sequencing, polling, lock ordering, and register access decisions live in consumers that combine these field constants with matching register offsets and AMD display register helpers.

## State And Data Effects

This chunk has no direct state effects. It does not read or write hardware, allocate memory, mutate driver objects, take locks, or define inline helper logic.

The constants indirectly affect hardware state when included by AMDGPU DCN 3.1.5 code and used to pack or extract register fields. Incorrect shifts or masks in this range could affect debug visibility, DMCU/ABM interrupt diagnosis, DisplayPort/AUX/DIG debug interpretation, HDMI/DP stream encoder diagnosis, Azalia codec programming, audio stream format selection, channel allocation, latency/FIFO accounting, CRC validation, sink descriptor exposure, LPIB snapshots, HBR/keepalive behavior, and codec power/reset fields.

## Dependencies

Visible and inferred dependencies:

- This file is a companion to `dcn_3_1_5_offset.h`; consumers need offset macros from that file plus these shift/mask macros to address and manipulate fields correctly.
- AMD display register helper macros conventionally consume `__SHIFT` and `_MASK` names to generate read/modify/write operations and field extraction. This chunk supplies constants only; helper definitions are elsewhere.
- Hardware block instance naming must match DCN 3.1.5 register tables used by display code. Repeated families such as `DP0`-`DP4`, `DP_AUX0`-`DP_AUX4`, `DIG0`-`DIG4`, and `AZF0STREAM0`-`AZF0STREAM15` depend on external instance-selection code using the same numbering.
- The Azalia macro families depend on HDA/HDMI/DP audio codec semantics. This header does not define legal field values, timing rules, or which fields are read-only, writeable, sticky, or write-one-to-clear.
- The source appears generated from an ASIC register database. Local source inspection can verify naming and values in this chunk but not whether they match silicon documentation.

## Risks And Invariants

- Boundary risk: line 52175 begins inside `fmt1_fmtdebugind`; the `FMT1_FMT_DEBUG_ID` through `FMT1_FMT_DEBUG3` macros and the address-block marker are before this chunk.
- Boundary risk: line 55372 stops inside `AZF0ENDPOINT0_AZALIA_F0_CODEC_CONVERTER_PARAMETER_AUDIO_WIDGET_CAPABILITIES`; later fields and masks for that register continue after the requested range.
- Macro pairing is not uniform. Debug registers often expose only `__SHIFT` values, while functional Azalia codec registers usually define both shift and mask constants. Tools must not assume every shift has a visible mask in this header slice.
- Many debug fields are full-register or shift-zero pass-through fields; others are packed state bits. Treating every debug register as a single opaque 32-bit value would lose DMCU, DIO, HPD, and HDMI stream debug subfield semantics.
- DMCU debug macros include internal memory, interrupt, request-state, and clock-enable signals. Mislabeling these fields can mislead low-level display debugging, especially around ABM/DMCU interrupt paths.
- Azalia fields include duplicated or alias-like definitions, such as output converter `STREAM_TYPE` and `STREAM_TYPE_R` sharing the same shift and mask. Consumers and generators need to preserve aliases rather than deduplicate them blindly.
- Repeated instance families are prone to generation or copy errors because names differ only by instance number or clock domain. Instance-count mismatches against DCN 3.1.5 hardware tables would cause missing or wrong debug/audio accessors.
- `_MASK` constants use `L`-suffixed 32-bit literals, including high-bit values such as `0x80000000L`. Consumer code should use unsigned-compatible register types to avoid sign-extension or signed-comparison mistakes.
- Header macro namespace is global after inclusion. Mixing incompatible ASIC-family shift/mask headers in one translation unit can create redefinition conflicts or silently select the wrong field layout if include ordering is wrong.

## Unresolved Cross-Chunk References

- The earlier part of `fmt1_fmtdebugind` is outside this chunk; this report only sees the tail of FMT1 debug fields.
- The rest of `azf0endpoint0_endpointind` follows this chunk, beginning with additional audio widget capability fields and masks after `CONNECTION_LIST__SHIFT`.
- File-level include guards, license/header metadata, earlier register blocks, later endpoint blocks, and final `#endif` are outside this line range.
- Actual register offsets for every visible field are unresolved here and must come from `dcn_3_1_5_offset.h` or generated register tables.
- Legal values, side effects, reset values, and access classes for these fields are not encoded in this chunk; they require hardware documentation or consumer code.
- Runtime users that map these macros into register lists, debugfs paths, audio programming paths, or DCN resource tables are outside this chunk.
