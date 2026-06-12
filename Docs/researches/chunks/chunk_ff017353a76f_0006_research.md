# Chunk Research: chunk_ff017353a76f_0006

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_offset.h`
Line range: 12840-15485

## Scope

This chunk is a generated AMD DCN 3.6.0 ASIC register offset header segment. It contains C preprocessor constants only: no functions, structs, runtime branches, or executable statements. The range begins in the middle of the `dce_dc_dsc2_dispdec_dscc_dispdec` register family, runs through HPO HDMI/DP display-output register blocks, DCHVM/DLPC/DPIA management registers, Azalia audio codec/index tables, stream tables, endpoint tables, input-endpoint tables, and ends at the file's closing `#endif`.

The chunk defines 2,303 macros in total: 1,289 `reg...` macros for MMIO register offsets plus paired `_BASE_IDX` macros, and 1,014 `ix...` macros for indexed Azalia/audio table offsets. Within this line range, every `_BASE_IDX` macro visible uses either base index `2` or `3`.

## APIs And Register Families

The visible API is the macro namespace exported by this header to AMDGPU display code. Consumers include this header and use symbolic names instead of numeric offsets when building register tables or issuing register reads/writes through generated access helpers.

The chunk starts with the tail of `regDSCC2_DSCC_*` definitions. These include DSC PPS config registers, DSC memory power control, squared-error and max-absolute-error counters, rate-buffer fullness counters, rate-control-buffer fullness counters, and test debug bus rotation. This block is partial because the addressBlock declaration and early `DSCC2` registers are before line 12840.

The next DSC blocks are complete within the chunk:

- `dce_dc_dsc2_dispdec_dsccif_dispdec`, `dce_dc_dsc2_dispdec_dsc_top_dispdec`, and `dce_dc_dsc2_dispdec_dsc_dcperfmon_dc_perfmon_dispdec`.
- `dce_dc_dsc3_dispdec_dscc_dispdec`, including config/status/interrupt/PPS/memory/error/rate/debug registers.
- `dce_dc_dsc3_dispdec_dsccif_dispdec`, `dce_dc_dsc3_dispdec_dsc_top_dispdec`, and `dce_dc_dsc3_dispdec_dsc_dcperfmon_dc_perfmon_dispdec`.

The HPO display-output portion defines:

- Top-level HPO and stream-mapper registers: `regHPO_TOP_*` and `regDP_STREAM_MAPPER_CONTROL0..3`.
- HPO perf monitor `regDC_PERFMON23_*`.
- HDMI link, FRL, stream encoder, AFMT, DME, VPG, and timing/transport block encoder registers for HDMI encoder 0.
- HPO DP stream encoder/APG/DME/VPG/SYM32 register sets for stream encoders 0 through 3.
- DP link encoder and DP DPHY SYM32 register sets for link/PHY instances 0 and 1.

The lower-management MMIO portion defines `regDCHVM_*` virtualization/IOMMU clock/memory/status registers, `regDLPC_*` low-power/controller counters and power-up controls, and `regDPIA_*` microcontroller/USB-C display-port-in-alt-mode management registers. The DPIA block includes per-port clock/reset/TPI status for ports 0 through 3, interrupt controls, RBBMIF timeout/status, microsecond reference control, glue control, and performance counter controls/data.

The Azalia/indexed portion switches from `reg` macros to `ix` macros. It defines HD-audio codec node, descriptor, sink info, controller CRC, stream, endpoint, and input-endpoint register indices:

- `ixAZALIA_F2_CODEC_*`, `ixAUDIO_DESCRIPTOR*`, `ixSINK_DESCRIPTION*`, `ixAZALIA_INPUT_CRC*`, and `ixAZALIA_CRC*`.
- Input codec/root constants such as `ixAZALIA_F2_CODEC_INPUT_*` and `ixAZALIA_F2_CODEC_ROOT_*`.
- `ixAZF0STREAM0..15_*`, each using the same five FIFO/latency/cumulative counter offsets.
- `ixAZF0ENDPOINT0..7_*`, each repeating the same output endpoint codec converter, pin, descriptor, sink-info, hot-plug, channel-status, interrupt-status, and endpoint FGCG disable indices.
- `ixAZF0INPUTENDPOINT0..7_*`, each repeating the same input endpoint converter and input-pin indices.

## Control Flow

There is no runtime control flow in this chunk. The effective "flow" is declarative and table-like:

1. Commented `addressBlock` and `base address` lines identify a hardware block.
2. A sequence of `#define` macros maps symbolic register/index names to numeric offsets.
3. For MMIO-style `reg...` definitions, nearly every register offset is immediately followed by a matching `<name>_BASE_IDX` macro.
4. Indexed Azalia `ix...` definitions do not have `_BASE_IDX` companions and use local table offsets instead.
5. The file terminates with `#endif` at line 15485, closing a header guard opened before this chunk.

The register instances are patterned rather than algorithmic. For example, DP stream encoder blocks repeat the same stream/APG/DME/VPG/SYM32 register names across instances 0, 1, 2, and 3 with different numeric offsets. Azalia stream and endpoint tables repeat identical local index layouts across stream IDs and endpoint IDs.

## State

This header has no mutable runtime state. Its compile-time state is the set of preprocessor symbols it adds to the translation unit. Important state encoded in the macro values includes:

- Hardware block identity in macro prefixes, such as `DSCC3`, `DP_STREAM_ENC2`, `DP_SYM32_ENC1`, `DP_DPHY_SYM321`, `DPIA_MU`, `AZF0ENDPOINT4`, and `AZF0INPUTENDPOINT7`.
- Register address/index values, usually hexadecimal constants.
- MMIO base index selection. In this chunk, 516 `_BASE_IDX` definitions use `2`, mostly for DC/DSC/DP/HVM/DLPC register blocks, and 129 use `3`, mostly for HPO HDMI and DPIA blocks.
- Repeated local table layouts for Azalia streams/endpoints, where different endpoint prefixes share the same small offsets such as `0x0001`, `0x0020`, `0x0054`, and `0x0068`.

Because these constants are global preprocessor names, a wrong value or duplicate semantic mapping would affect every compiled consumer that uses the symbol.

## Dependencies

This chunk depends on the surrounding generated header conventions:

- Earlier lines provide the include guard, file banner, preceding address blocks, and the beginning of the partial `DSCC2` block.
- Register field mask/shift headers elsewhere in the ASIC register tree are needed to interpret individual bits within these offsets; this file only supplies offsets and base indices.
- AMDGPU/DC register access code must know how to combine a `reg...` macro with its `_BASE_IDX` value and the device's register base table.
- Consumers of `ix...` Azalia macros must access the appropriate indexed register aperture or codec verb/index mechanism; these are not direct MMIO `reg...` addresses in this header style.
- Hardware correctness depends on the DCN 3.6.0 register database that generated this file. The comments name address blocks and base addresses, but no validation code is present here.

## Risks And Edge Cases

- The chunk starts at a `_BASE_IDX` line for `regDSCC2_DSCC_PPS_CONFIG4_BASE_IDX`, so standalone analysis of this range misses the corresponding `regDSCC2_DSCC_PPS_CONFIG4` offset and the addressBlock metadata for the beginning of `DSCC2`.
- Numeric offsets are densely patterned but not uniformly contiguous. Some blocks intentionally skip values, such as DSC debug/control gaps, DP SYM32 metadata/MSA gaps, DPHY test-pattern gaps, Azalia endpoint gaps, and HDMI encoder gaps. Code must not infer absent registers by arithmetic unless a higher-level table explicitly permits it.
- Base index `2` versus `3` is semantically important. Accidentally pairing a register offset with the wrong `_BASE_IDX` can address the wrong MMIO aperture even when the offset value looks valid.
- The `ixAZALIA_F2_CODEC_PIN_CONTROL_AUDIO_DESCRIPTOR` and `ixAZALIA_F2_CODEC_PIN_CONTROL_AUDIO_DESCRIPTOR_DATA` macros both map to `0x3776`; this may be an intentional alias, but consumers should treat it as a shared hardware index rather than two independent registers.
- Many Azalia endpoint blocks repeat identical local offsets for endpoint instances 0 through 7. Manual edits or generated-database drift could create subtle per-endpoint inconsistencies that are hard to detect from C syntax alone.
- The final `#endif` is visible in this chunk, but the opening guard is outside it. Any merged report should confirm the whole header guard and whether any content follows in generated variants.

## Unresolved Cross-Chunk References

- The opening of the file, include guard name, generation metadata, and earlier register families are outside this chunk.
- The start of the `dce_dc_dsc2_dispdec_dscc_dispdec` address block and the missing `regDSCC2_DSCC_PPS_CONFIG4` offset are in the previous chunk.
- Bitfield mask/shift definitions for the registers named here are not in this offset header chunk and must be researched in neighboring `*_sh_mask.h` or related generated ASIC headers.
- Actual call sites that consume these macros, including register table initializers and read/write helpers in AMDGPU DC code, are outside this chunk.
- The semantic meaning of individual hardware fields, reset values, access permissions, and side effects cannot be derived from these offset-only definitions.
