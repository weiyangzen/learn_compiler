# Chunk Research: chunk_c67c81e15951_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_offset.h`
Line range: 12828-15513

## Scope

This chunk is a middle slice of the generated DCN 3.1.6 register-offset header. It contains C preprocessor constants only: `#define` symbols for memory-mapped display registers (`reg*` plus matching `*_BASE_IDX`) and indexed indirect registers (`ix*`). There are no functions, structs, enums, inline helpers, includes, or executable statements in this range.

The requested range begins inside the `dce_dc_dcio_dcio_uniphy5_dispdec` block and ends inside the `azf0inputendpoint1_inputendpointind` block. The complete visible content covers the tail of UNIPHY5 reserved macro-control offsets, all UNIPHY6 reserved macro-control offsets, panel power sequencing instances 0-1, DSC instances 0-2, HPO/DP/HDMI stream and link encoder blocks, DCHVM, legacy VGA indirect indexes, and a large set of Azalia/HDA audio indirect codec, stream, endpoint, and input-endpoint indexes.

## APIs And Data Defined

- The `reg*` macros define register offsets used by AMD display MMIO access tables. Each normal offset macro is paired with a `*_BASE_IDX` macro, almost always value `2` in this chunk.
- The `ix*` macros define indirect register indexes, generally with base address comments of `0x0`. These do not have `*_BASE_IDX` companions in this chunk.
- The chunk starts with `regDCIO_UNIPHY5_UNIPHY_MACRO_CNTL_RESERVED32_BASE_IDX` at line 12828, so the corresponding `regDCIO_UNIPHY5_UNIPHY_MACRO_CNTL_RESERVED32` offset and earlier UNIPHY5 reserved offsets are outside the requested range.
- Complete register-offset blocks visible in the chunk include:
  - `dce_dc_dcio_dcio_uniphy6_dispdec`, base `0x1440`: `regDCIO_UNIPHY6_UNIPHY_MACRO_CNTL_RESERVED0` through `RESERVED57`, each with base index `2`.
  - `dce_dc_pwrseq0_dispdec_pwrseq_dispdec`, base `0x0`, and `dce_dc_pwrseq1_dispdec_pwrseq_dispdec`, base `0x1b0`: GPIO power sequence controls, panel power sequence state/delays/reference dividers, backlight PWM controls, register lock, and spare registers.
  - DSC instance blocks for `DSCC0/1/2`, `DSCCIF0/1/2`, `DSC_TOP0/1/2`, and associated `DC_PERFMON19/20/21`: compressor configuration/status/interrupts, PPS config registers `0`-`22`, error/stat counters, rate-buffer fullness, debug rotate controls, top/debug controls, and perf counter registers.
  - HPO and high-performance output blocks: `regHPO_TOP_*`, `regDP_STREAM_MAPPER_CONTROL0`-`3`, `regDC_PERFMON22_*`, HDMI stream encoder 0 `AFMT5/DME5/VPG5`, DP stream encoders 0-3, `APG0`-`3`, `DME6`-`9`, `VPG6`-`9`, DP Sym32 encoders 0-3, DP link encoders 0-1, and DP DPHY Sym32 blocks 0-1.
  - `dce_dc_dchvm_hvm_dispdec`, base `0x0`: `regDCHVM_CTRL0`, memory page control, clock control, RIOMMU control, fault address/status, and RIOMMU status.
- Indirect register blocks visible in the chunk include:
  - VGA indexed registers: sequencer indexes `ixSEQ00`-`ixSEQ04`, CRT controller indexes `ixCRT00`-`ixCRT22` with gaps, graphics controller indexes `ixGRA00`-`ixGRA08`, and attribute controller indexes `ixATTR00`-`ixATTR14`.
  - Azalia F2 codec blocks: output endpoint converter/pin parameters, 14 audio descriptors, sink information/manufacturer/product/port identifiers plus sink descriptions, input endpoint converter/pin parameters, and root function parameters.
  - Azalia CRC result blocks: input CRC0/CRC1 and output CRC0/CRC1 channel results for channels 0-7.
  - Azalia F0 stream blocks 0-15: each stream exposes FIFO size/status, status descriptor, FIFO write pointer, and cumulative request count indexes.
  - Azalia F0 output endpoint blocks 0-7: each repeats converter capabilities/format/channel/stream/digital controls, stream formats/rates, stripe/ramp/GTC controls, pin capabilities/sense/widget/channel-speaker controls, audio descriptors 0-13, multichannel/lipsync/HBR/sink info, hot-plug and unsolicited response controls, codec status overrides, LPIB snapshots, coding/format/wireless/keepalive controls, and audio enable/interrupt status indexes.
  - Azalia F0 input endpoint 0 is complete in the chunk. Input endpoint 1 begins at line 15497 and continues beyond the requested range; this chunk includes it through `ixAZF0INPUTENDPOINT1_AZALIA_F0_CODEC_INPUT_PIN_CONTROL_CHANNEL_ALLOCATION`.

## Control Flow

There is no runtime control flow in this chunk. The macros are compile-time constants consumed by AMD DC code through generated register lists and token-pasting macros.

Typical downstream control flow is indirect:

1. A DCN 3.1.6 implementation includes this offset header and the matching shift/mask header.
2. Register table macros paste a logical register name into the generated `reg*`/`*_BASE_IDX` or `ix*` names.
3. MMIO helpers combine a `reg*` offset with its base segment index, or use an `ix*` value as an indirect register selector.
4. Display, audio, DSC, HPO, power sequencing, and diagnostics code then reads or writes the resolved register address.

Bad values here do not change C branch structure directly, but they redirect later hardware accesses. That can change panel power sequencing, backlight PWM, DSC setup, high-performance output programming, DP/HDMI packet generation, audio endpoint setup, VGA compatibility access, or performance/CRC diagnostics.

## State And Data Effects

- The chunk itself has no mutable state and performs no hardware reads or writes.
- Its constants become compile-time data for register access tables.
- Visible state domains represented by the macros include UNIPHY reserved macro-control state, panel/GPIO/backlight power sequencing state, DSC compressor configuration and statistics, DC/HPO performance counters, HPO DP/HDMI stream state, DP Sym32/link/DPHY state, DCHVM/RIOMMU status and fault state, VGA indirect state, and Azalia/HDA audio codec/stream/endpoint state.
- `*_BASE_IDX` values are part of address derivation. In this chunk, visible `reg*` pairs use base index `2`; using the right numeric offset with the wrong base index would still compile but point at the wrong register segment.
- The indirect `ix*` values are register selector numbers, not ordinary MMIO offsets with a base-index pair. Consumers must use the proper indirect access path for these symbols.

## Dependencies

- This header depends on the generated AMD register database for DCN 3.1.6. The comments identify address blocks and base addresses, but the source database or generator is not present in this chunk.
- The matching field definitions are expected in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_sh_mask.h`; this chunk only defines offsets/indexes, not bit masks or shifts.
- Consumers depend on AMD display register-access helpers and register-table macros elsewhere in the driver to combine `reg*`, `*_BASE_IDX`, and `ix*` constants with SoC base-address data.
- HPO, DSC, PWRSEQ, DCHVM, VGA, and Azalia implementation files outside this chunk provide the actual programming order, polling, locking, and error handling.
- Neighboring chunks of this same file are required for complete block definitions: UNIPHY5 begins before line 12828, and `AZF0INPUTENDPOINT1` continues after line 15513.

## Risks And Invariants

- Exact numeric fidelity is the main invariant. This is generated hardware ABI data; changing an offset, index, base index, instance number, or suffix can silently misprogram hardware or break token-pasting consumers.
- Offset/base-index pairs must remain paired for `reg*` macros. The first line of the chunk is a dangling base-index macro for an offset defined before the chunk, so chunk-local pair validation must account for the previous chunk.
- Repeated instance blocks are intentionally regular but not interchangeable. DSC0/1/2 use different offsets and perfmon numbers; DP stream encoders 0-3, Sym32 encoders 0-3, APG/DME/VPG instances, and endpoint/stream indexes repeat a common shape with instance-specific prefixes.
- Gaps in numeric values are intentional in generated hardware maps. Examples include DSC debug/control gaps, HPO register spacing, VGA index gaps, Azalia pin-control gaps, and endpoint control ranges.
- `ix*` symbols look similar to `reg*` symbols but represent indirect indexes. Treating an `ix*` value as a direct MMIO offset would access the wrong hardware path.
- The `RESERVED*` UNIPHY macros still form part of the public generated interface. Removing or renaming them can break code that preserves register maps, debug dumps, or generated table alignment.
- This line range is not a standalone compilable header fragment; it lacks the include guard opening/closing and starts/ends inside logical address blocks.

## Unresolved Cross-Chunk References

- Lines before 12828 contain the start of `dce_dc_dcio_dcio_uniphy5_dispdec`, including its block comment, base address `0x10e0`, and `regDCIO_UNIPHY5_UNIPHY_MACRO_CNTL_RESERVED0` through the offset for `RESERVED32`.
- Lines after 15513 contain the rest of `azf0inputendpoint1_inputendpointind`, including hot-plug, unsolicited response force, configuration default, LPIB snapshot/LPIB/timer, input status, and infoframe indexes, followed by additional input endpoint blocks.
- Field-level meanings and valid bit encodings are unresolved without the matching `dcn_3_1_6_sh_mask.h` content and the hardware programming sequences in consumer source files.
- Absolute addresses are unresolved from this chunk alone because `*_BASE_IDX` must be combined with generated base-address tables/macros outside the chunk.
- The chunk does not show which ASIC resource tables instantiate these macros, so exact runtime users for each register family must be traced in DCN 3.1.6 display, HPO, DSC, audio, power sequencing, and diagnostics code.
