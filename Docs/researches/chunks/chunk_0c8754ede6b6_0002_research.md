# Chunk Research: chunk_0c8754ede6b6_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_1_offset.h`  
Line range: 2586-5136

## Scope

This chunk is a generated-style AMD DCN 2.0.1 register-offset header slice. It contains preprocessor constants only: `#define mm... <offset>` register-address macros and matching `#define mm..._BASE_IDX <base-index>` macros. There are no C functions, structs, enums, variables, branches, loops, or executable statements in this range.

The requested range contains 2,416 `#define` lines: 1,208 register-offset macros and 1,208 matching `_BASE_IDX` macros. Every visible `_BASE_IDX` value is `2`. The visible offsets start at `mmDSCL2_LB_MEMORY_CTRL` (`0x0fdc`) and end at `mmDC_I2C_TRANSACTION2` (`0x1eb0`), though the register map is grouped into non-contiguous address blocks.

## APIs And Entry Points

The public API surface is macro-only. Any C file including this header can refer to the generated symbolic register offsets and their base-index selectors. Typical AMDGPU/DC code consumes these names through generated register lists or register-access helpers that combine an `mm...` offset with its `mm..._BASE_IDX` constant and companion shift/mask definitions from related headers.

Major visible register groups:

- Tail of DPP2 scaler definitions: `mmDSCL2_LB_MEMORY_CTRL` through `mmDSCL2_OBUF_MEM_PWR_CTRL`.
- DPP2 color-management block `dce_dc_dpp2_dispdec_cm_dispdec`: `mmCM2_*` controls for input CSC, gamut remap, degamma, blend gamma, output CSC, shaper, 3D LUT, and test/debug registers.
- DPP3 display pipe blocks: `mmDPP_TOP3_*`, `mmCNVC_CFG3_*`, `mmCNVC_CUR3_*`, `mmDSCL3_*`, and `mmCM3_*`.
- MPC/MPCC blocks: `mmMPCC0_*` through `mmMPCC4_*`, `mmMPC_*` configuration and output CSC macros, and `mmMPCC_OGAM0_*` through `mmMPCC_OGAM4_*` output-gamma RAM controls.
- OPP output blocks for instances 0 and 1: `mmFMT0_*`, `mmDPG0_*`, `mmOPPBUF0_*`, `mmOPP_PIPE0_*`, `mmOPP_PIPE_CRC0_*`, and the corresponding instance-1 variants, plus `mmOPP_TOP_CLK_CONTROL`.
- OPTC blocks: `mmODM0_*`, `mmODM1_*`, full `mmOTG0_*` and `mmOTG1_*` timing/CRC/update/GSL/DRR register sets, and misc `mmDWB_SOURCE_SELECT`, `mmGSL_SOURCE_SELECT`, `mmOPTC_CLOCK_CONTROL`.
- Beginning of DIO I2C block: `mmDC_I2C_CONTROL` through `mmDC_I2C_TRANSACTION2`.

## Control Flow

There is no runtime control flow in this chunk. Preprocessor control flow is also absent inside the requested range; the file-level include guard is opened earlier and closed later outside this slice.

The effective compile-time flow is linear macro publication:

1. `// addressBlock:` and `// base address:` comments group the generated register constants by hardware block.
2. Each register offset macro is immediately followed by its `_BASE_IDX` macro.
3. Consumer code later selects a macro pair and passes it to SOC15/DC register access machinery; this chunk itself performs no reads, writes, validation, or address arithmetic.

## State And Side Effects

This chunk has no mutable state and no runtime side effects. Its only side effect is preprocessor namespace population with `mm...` and `mm..._BASE_IDX` macro names.

The macro values encode hardware state addresses rather than software state. Correctness depends on preserving the generated one-to-one pairing between each symbolic register name and its base-index selector. All visible base-index selectors are `2`, so consumers are expected to route these registers through the same DCN display register base segment.

## Dependencies

This chunk depends on the file-level license and include guard defined before the requested range. It also depends on generated naming conventions shared across AMD display headers:

- Register access helpers expect the `mm` prefix and `_BASE_IDX` suffix conventions.
- Companion DCN 2.0.1 shift/mask headers define bitfield layout for many of these same registers.
- Driver register tables and macros may use token-pasting or fixed symbolic names, so the macro names are part of the ABI-like source contract.
- The `// addressBlock:` comments mirror hardware block metadata from AMD's register generator. They do not affect compilation, but they are useful for mapping register names to display pipeline components.

The functional consumers are outside this header, primarily AMDGPU DCN display code that programs DPP color/scaler state, MPC composition state, OPP output formatting, OPTC timing generation, and DIO I2C/DDC transactions.

## Risks And Edge Cases

- The file is generated-style data. Manual edits to names, offsets, or `_BASE_IDX` values can silently redirect MMIO accesses to the wrong register.
- Macro names are API-significant. Changing instance numbers such as `CM2` versus `CM3`, `OTG0` versus `OTG1`, or `MPCC_OGAM4` versus another output-gamma block can break token-pasted register lists even if the numeric value appears plausible.
- The one-to-one offset/base-index pairing is an important invariant. This chunk happens to contain balanced pairs, but it starts and ends inside larger hardware blocks, so block-level completeness cannot be inferred from the line range.
- All visible `_BASE_IDX` values are `2`; a single inconsistent value would likely select the wrong SOC15 register base while leaving the offset unchanged.
- Several blocks are repeated hardware instances with similar register names and shifted offsets. Copy/paste mistakes across instance suffixes would be hard to detect by type checking because all entries are simple integer macros.
- Address-block comments are not enforced by the compiler. If a macro is moved under the wrong comment, generated documentation or human audits may be misled even though the C preprocessor still accepts it.

## Unresolved Cross-Chunk References

- The chunk begins inside the DPP2 DSCL block. Earlier lines contain the start of `dce_dc_dpp2_dispdec_dscl_dispdec`, including `mmDSCL2_OTG_V_BLANK`, `mmDSCL2_RECOUT_START`, `mmDSCL2_RECOUT_SIZE`, `mmDSCL2_MPC_SIZE`, and `mmDSCL2_LB_DATA_FORMAT`.
- The chunk ends inside `dce_dc_dio_dout_i2c_dispdec`. The next lines continue with `mmDC_I2C_TRANSACTION3`, `mmDC_I2C_DATA`, `mmDC_I2C_EDID_DETECT_CTRL`, `mmDC_I2C_READ_REQUEST_INTERRUPT`, and then later DIO/HPD blocks.
- The file-level include guard and the final `#endif` are outside this range.
- Consumers and semantic meaning for individual bitfields are not visible here; they require companion shift/mask headers and AMDGPU/DC source files that perform the actual register reads and writes.
