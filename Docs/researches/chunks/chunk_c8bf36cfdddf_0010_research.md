# Chunk Research: chunk_c8bf36cfdddf_0010

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_sh_mask.h`  
Line range: 22392-24877

## Scope

This chunk is part of a generated AMD DCN 2.1 register shift/mask header. It contains preprocessor constants only: no functions, structs, runtime branches, or storage definitions are introduced here. The visible lines define field bit positions (`__SHIFT`) and bit masks (`_MASK`) for parts of the MPC/MPCC color pipeline, especially MPCC output gamma (`MPCC_OGAM*`) and MPC output color-space conversion (`MPC_OUT*_CSC*`).

The chunk starts in the middle of the `MPCC_OGAM2_MPCC_OGAM_RAMB_END_CNTL2_G` register definition and ends in the middle of the `MPC_OUT3_CSC_C21_C22_A` register definition. Both boundaries therefore require neighboring chunks for complete register-block coverage.

## APIs and Definitions

The "API" exported by this chunk is a large set of C preprocessor symbols consumed by AMD display register-helper macros. The naming convention is:

- `<register>__<field>__SHIFT` gives the field's starting bit.
- `<register>__<field>_MASK` gives the field's bit mask within a 32-bit register value.
- Comment lines such as `//MPCC_OGAM3_MPCC_OGAM_MODE` identify the hardware register whose field constants follow.
- `// addressBlock: ...` comments delimit generated hardware address blocks but do not define code.

Main register families visible in this chunk:

- Completion of `MPCC_OGAM2_MPCC_OGAM_RAMB_*`: final RAMB end-control and region-pair constants for MPCC OGAM instance 2. Region pair registers cover regions `0_1` through `32_33`, with LUT offset fields at bits `0` and `16`, segment-count fields at bits `12` and `28`, and masks such as `0x000001FFL`, `0x00007000L`, `0x01FF0000L`, and `0x70000000L`.
- Full `MPCC_OGAM3` through `MPCC_OGAM7` blocks in address blocks `dce_dc_mpc_mpcc_ogam3_dispdec` through `dce_dc_mpc_mpcc_ogam7_dispdec`. Each instance repeats the same generated layout:
  - `MPCC_OGAM_MODE`: 2-bit `MPCC_OGAM_MODE`.
  - `MPCC_OGAM_LUT_INDEX`: 9-bit LUT index mask `0x000001FFL`.
  - `MPCC_OGAM_LUT_DATA`: 19-bit LUT data mask `0x0007FFFFL`.
  - `MPCC_OGAM_LUT_RAM_CONTROL`: write-enable color mask bits `0..2`, RAM select at bit `3`, and config status at bits `4..5`.
  - `RAMA` and `RAMB` start controls for B/G/R channels: region start at bit `0` with mask `0x0003FFFFL`, start segment at bit `20` with mask `0x07F00000L`.
  - `RAMA` and `RAMB` slope controls: linear slope at bit `0` with mask `0x0003FFFFL`.
  - `RAMA` and `RAMB` end controls: `END_CNTL1_*` carries 16-bit end values, while `END_CNTL2_*` carries 16-bit end slope and end base fields split across low/high halves.
  - `RAMA_REGION_*_*` and `RAMB_REGION_*_*`: 17 region-pair registers per RAM bank, covering regions `0..33`.
- Start of address block `dce_dc_mpc_mpc_ocsc_dispdec`:
  - `MPC_OUT_CSC_COEF_FORMAT`: one bit each for OCSC coefficient format on outputs 0 through 3.
  - `MPC_OUT0_CSC_*`, `MPC_OUT1_CSC_*`, `MPC_OUT2_CSC_*`: complete mode and matrix coefficient A/B banks for outputs 0, 1, and 2.
  - `MPC_OUT3_CSC_MODE`, `MPC_OUT3_CSC_C11_C12_A`, `MPC_OUT3_CSC_C13_C14_A`, and part of `MPC_OUT3_CSC_C21_C22_A`: output 3 CSC block begins here but continues past this chunk.

Within the requested range there are 2,095 `#define` lines: 1,047 shift constants and 1,048 mask constants. The one-count imbalance is because the line range begins after two shift definitions for `MPCC_OGAM2_MPCC_OGAM_RAMB_END_CNTL2_G` and ends before the matching `MPC_OUT3_CSC_C21_C22_A__MPC_OCSC_C22_A_MASK`.

## Control Flow

There is no executable control flow in this chunk. All behavior is compile-time macro substitution. Runtime control flow appears in consumers that use these constants through register-helper abstractions:

- MPC OGAM programming selects RAM A or RAM B, writes LUT indices/data, programs piecewise-linear region fields, then switches/bypasses output gamma mode.
- MPC output CSC programming writes coefficient format, selects an OCSC mode, and writes matrix coefficient pairs into A or B coefficient-bank registers.

The visible constants encode the bit layout used by those runtime flows but do not themselves choose modes, sequence hardware writes, or validate values.

## State and Data Model

This chunk defines symbolic metadata for memory-mapped hardware registers. The runtime state represented by the fields includes:

- Per-MPCC OGAM mode and LUT programming state for MPCC instances 2 through 7, with full coverage for instances 3 through 7 in this chunk.
- Dual OGAM RAM bank state (`RAMA` and `RAMB`), where each bank carries B/G/R start, slope, end, and exponential-region table metadata.
- Per-output CSC coefficient format and matrix bank state for MPC outputs 0 through 3, with output 3 incomplete at the chunk end.

The macros use 32-bit register masks with an `L` suffix. They do not allocate memory or hold mutable state; mutable state lives in the hardware registers addressed by the matching offset header and in driver-side register tables.

## Dependencies and Consumers

This header depends on the matching DCN 2.1 offset header for register addresses. Files in the DCN 2.1 display stack include both `dcn/dcn_2_1_0_offset.h` and this shift/mask header, for example `dmub/src/dmub_dcn21.c`, `dc/irq/dcn21/irq_service_dcn21.c`, GPIO translation/factory code, and `dc/resource/dcn21/dcn21_resource.c`.

The register abstractions in `display/dc/mpc/dcn20/dcn20_mpc.h` show how these names are consumed:

- `SRII(MPCC_OGAM_RAMA_START_CNTL_B, MPCC_OGAM, inst)` and similar macros build per-instance register address tables for MPCC OGAM.
- `SRII(CSC_MODE, MPC_OUT, inst)` and coefficient-pair entries build per-output CSC register address tables.
- `SF(MPC_OUT0_CSC_MODE, MPC_OCSC_MODE, mask_sh)` and `SF(MPCC_OGAM0_MPCC_OGAM_RAMA_REGION_0_1, ...)` bind generated shift/mask constants into driver mask/shift structs.

Runtime consumers visible elsewhere include:

- `dcn20_program_output_csc()` in `display/dc/hwss/dcn20/dcn20_hwseq.c`, which chooses adjusted or default CSC programming and calls MPC function pointers.
- `mpc3_set_output_csc()` and `mpc3_set_ocsc_default()` in `display/dc/mpc/dcn30/dcn30_mpc.c`, which use `MPC_OCSC_*` masks/shifts to program color matrix registers. These functions are later-generation examples of the same register-helper pattern.
- Output gamma programming through MPC function pointers such as `set_output_gamma`, where the OGAM RAM A/B region and LUT constants are used to program hardware PWL transfer functions.

## Risks and Edge Cases

- Generated-header drift is high impact. Any incorrect shift or mask silently corrupts hardware register programming at compile time; there is no local validation in this header.
- The chunk cuts through register definitions. The starting `MPCC_OGAM2_MPCC_OGAM_RAMB_END_CNTL2_G` shifts are outside the chunk, and the ending `MPC_OUT3_CSC_C21_C22_A__MPC_OCSC_C22_A_MASK` is outside the chunk. A merged report must not infer those missing lines solely from this chunk.
- Repetition across MPCC instances creates copy/paste-generation risk. Instances 3 through 7 are expected to be structurally identical; a single inconsistent mask or field name would break only one instance while looking visually similar.
- Older DCN 2.1 OCSC mode masks in this chunk do not include `MPC_OCSC_MODE_CURRENT` fields visible in some later DCN headers. Consumers must use the mask set matching this ASIC generation.
- The `MPCC_OGAM_LUT_RAM_CONTROL` fields have stateful hardware behavior: write-enable masks, RAM selection, and config status must be sequenced correctly by consumers. This header provides only bit layout, not ordering constraints.
- CSC coefficient pairs pack two signed/fixed-point values into low/high 16-bit halves. Consumers must preformat coefficient values correctly before applying these masks.

## Unresolved Cross-Chunk References

- Previous chunk: needed for the beginning of the `MPCC_OGAM2_MPCC_OGAM_RAMB_*` block, including earlier RAMB start/slope/end fields and the missing shift lines for `MPCC_OGAM2_MPCC_OGAM_RAMB_END_CNTL2_G`.
- Previous chunk: likely contains complete `MPCC_OGAM0`, `MPCC_OGAM1`, and most of `MPCC_OGAM2`; needed to determine whether all MPCC instances share identical field layouts.
- Next chunk: needed for the rest of the `MPC_OUT3_CSC_*` block, including the missing high-half mask for `C21_C22_A`, the rest of output 3 A/B coefficient registers, and any following MPC OCSC debug or denorm registers.
- Matching offset file `dcn_2_1_0_offset.h`: required to pair these masks/shifts with actual register addresses and base indices.
- MPC construction tables for DCN 2.1 resources: required to confirm the maximum active MPCC/OPP instance count and whether all generated instances in this chunk are instantiated on all Renoir/DCN 2.1 variants.
