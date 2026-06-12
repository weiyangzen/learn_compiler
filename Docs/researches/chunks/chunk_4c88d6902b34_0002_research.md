# Chunk Research: chunk_4c88d6902b34_0002

Source path: `sources/linux/drivers/accel/habanalabs/include/gaudi/asic_reg/gaudi_blocks.h`  
Line range: 4305-4974

## Scope

This chunk is the final portion of the Gaudi block-address header. It consists entirely of C preprocessor `#define` constants for memory-mapped hardware block base addresses, maximum offsets, and section sizes, followed by the file's closing include guard at line 4974. There are no functions, types, inline helpers, conditionals, or executable statements in this range.

The visible register-map coverage starts inside the `TPC3_EML_TPC_CFG` macro family, then defines the full visible block families for `TPC4`, `TPC5`, `TPC6`, and most of `TPC7`.

## APIs And Macro Surface

The API exposed by this chunk is a set of compile-time constants consumed by Gaudi driver code that needs to address ASIC blocks. The naming pattern is regular:

- `mm<block>_BASE` constants are 64-bit physical or MMIO base addresses with an `ull` suffix.
- `<block>_MAX_OFFSET` constants define the largest offset range expected for a block.
- `<block>_SECTION` constants define the section span used by the generated block map.

The chunk exposes the tail of `TPC3`:

- `mmKERNEL_TENSOR_15_TPC3_EML_TPC_CFG_BASE`, plus its `MAX_OFFSET` and `SECTION`.
- `mmKERNEL_SYNC_OBJECT_TPC3_EML_TPC_CFG_BASE`, `mmKERNEL_TPC3_EML_TPC_CFG_BASE`.
- `mmQM_TENSOR_0_TPC3_EML_TPC_CFG_BASE` through `mmQM_TENSOR_15_TPC3_EML_TPC_CFG_BASE`.
- `mmQM_SYNC_OBJECT_TPC3_EML_TPC_CFG_BASE`, `mmQM_TPC3_EML_TPC_CFG_BASE`.
- `mmTPC3_EML_TPC_QM_BASE` and `mmTPC3_EML_CS_BASE`.

The chunk then defines repeated EML block sets for `TPC4`, `TPC5`, `TPC6`, and `TPC7`:

- ROM table: `mmTPC<N>_ROM_TABLE_BASE`, max offset `0x1000`, section `0x1000`.
- CoreSight or trace/debug style blocks: `EML_SPMU`, `EML_ETF`, `EML_STM`, `EML_CTI`, `EML_FUNNEL`.
- Bus monitors: `EML_BUSMON_0` through `EML_BUSMON_3`.
- TPC configuration: `EML_CFG`, `EML_TPC_CFG`.
- Kernel tensor configuration: `KERNEL_TENSOR_0` through `KERNEL_TENSOR_15` under `TPC<N>_EML_TPC_CFG`.
- Kernel sync object and kernel TPC config subblocks.
- Queue-manager tensor configuration: `QM_TENSOR_0` through `QM_TENSOR_15` under `TPC<N>_EML_TPC_CFG`.
- Queue-manager sync object and QM TPC config subblocks.
- TPC queue manager block: `mmTPC<N>_EML_TPC_QM_BASE`.
- Control/status block: `mmTPC<N>_EML_CS_BASE`.

For `TPC4` through `TPC7`, the top-level TPC base stride is `0x200000`:

- `TPC4_ROM_TABLE_BASE`: `0x7FFF800000`
- `TPC5_ROM_TABLE_BASE`: `0x7FFFA00000`
- `TPC6_ROM_TABLE_BASE`: `0x7FFFC00000`
- `TPC7_ROM_TABLE_BASE`: `0x7FFFE00000`

Within each full TPC block, the repeated addresses follow the same layout. Examples:

- `EML_TPC_CFG_BASE` is at `ROM_TABLE_BASE + 0x41000`.
- Kernel tensor bases start at `EML_TPC_CFG_BASE + 0x400` and advance by `0x38`.
- Kernel sync object base is at `EML_TPC_CFG_BASE + 0x780`.
- Kernel TPC config base is at `EML_TPC_CFG_BASE + 0x788`.
- QM tensor bases start at `EML_TPC_CFG_BASE + 0xA00` and advance by `0x38`.
- QM sync object base is at `EML_TPC_CFG_BASE + 0xD80`.
- QM TPC config base is at `EML_TPC_CFG_BASE + 0xD88`.
- `EML_TPC_QM_BASE` is at `ROM_TABLE_BASE + 0x42000`.

## Control Flow

There is no runtime control flow in this chunk. The only preprocessor-control visible here is the closing include guard:

- Line 4974 closes `GAUDI_BLOCKS_H_` with `#endif`.

The include guard opening is outside this chunk and must be resolved by earlier lines. Since this chunk ends the file, any macros missing before line 4974 are not defined later in this header.

## State And Data Model

The state represented here is static hardware address-map state for Gaudi TPC EML blocks. The constants encode:

- Base MMIO addresses for individual blocks.
- Legal or expected maximum offsets per block.
- Section spans used to describe block address windows.

Notable repeated size values:

- Most small EML trace/debug blocks use `MAX_OFFSET 0x1000` and `SECTION 0x1000`.
- `EML_STM` uses `MAX_OFFSET 0x1000` and `SECTION 0x2000`.
- `EML_BUSMON_3` uses `MAX_OFFSET 0x1000` and `SECTION 0x36000`, much larger than bus monitors 0-2.
- `EML_CFG` uses `MAX_OFFSET 0x3380` and `SECTION 0x1000`, so the maximum offset exceeds the section size. Consumers need to understand whether `SECTION` means register-map stride/group size rather than an access bound.
- `EML_TPC_CFG` uses `MAX_OFFSET 0xE400` and `SECTION 0x4000`.
- Tensor subblocks use `MAX_OFFSET 0x3800` and `SECTION 0x3800`.
- Sync-object subblocks use `MAX_OFFSET 0x8000` and `SECTION 0x8000`.
- Kernel and QM TPC config subblocks use `MAX_OFFSET 0xB800` and `SECTION 0x2780`.
- `EML_TPC_QM` uses `MAX_OFFSET 0xD040` and `SECTION 0x1BD000`.
- `EML_CS` uses `MAX_OFFSET 0x1000`; section is present for `TPC3`, `TPC4`, `TPC5`, and `TPC6`.

The `ull` suffix on base constants matters because these addresses exceed 32-bit range. Offset and section constants do not use a suffix in this chunk, so arithmetic involving them depends on the consumer expression type and usual integer promotions.

## Dependencies

This chunk depends on the surrounding generated header conventions rather than local declarations:

- Consumers must include this header to resolve symbolic block names into numeric MMIO addresses.
- The `mm` prefix convention is shared with other Gaudi ASIC register headers and likely used by generated register access code or tables.
- Driver code that computes per-TPC addresses may depend on the regular naming and numeric stride shown here.
- The include guard `GAUDI_BLOCKS_H_` is opened before this chunk and closed in this chunk.

There are no local includes, typedefs, enums, structs, or functions in the range. There are also no direct references to symbols defined elsewhere, only new macro definitions.

## Risks

- The range starts at line 4305 in the middle of the larger `TPC3` map. A reader using only this chunk sees the tail of `TPC3` but not its ROM, trace/debug, EML config, or kernel tensor 0-14 definitions.
- The macro families are highly repetitive and generated-looking. Manual edits are risky because a single typo in a base address, tensor index, suffix, max offset, or section value would silently compile and could route MMIO access to the wrong hardware block.
- `SECTION` is not always greater than or equal to `MAX_OFFSET`. For example, `TPC<N>_EML_CFG_MAX_OFFSET` is `0x3380` while `TPC<N>_EML_CFG_SECTION` is `0x1000`; `KERNEL_TPC<N>_EML_TPC_CFG_MAX_OFFSET` is `0xB800` while section is `0x2780`; and `EML_TPC_QM_SECTION` is much larger than its max offset. Consumers must not assume `SECTION` is a simple bounds limit without checking the generated-header semantics.
- The `TPC7_EML_CS` block at lines 4971-4972 defines `mmTPC7_EML_CS_BASE` and `TPC7_EML_CS_MAX_OFFSET`, but no visible `TPC7_EML_CS_SECTION` appears before the file closes at line 4974. Earlier TPCs in this chunk include `TPC<N>_EML_CS_SECTION 0x1000`. This asymmetry may be intentional generator output, a truncation/omission in the source header, or a split-boundary artifact from upstream generation, but because line 4974 is the file end guard there is no later definition in this file.
- Since base addresses are 64-bit but offset constants are unsuffixed, careless consumers could overflow if they store computed addresses in 32-bit types.

## Unresolved Cross-Chunk References

- The `TPC3` macro family begins before this chunk. Lines before 4305 must be consulted for `TPC3_ROM_TABLE`, `TPC3_EML_*`, `TPC3_EML_CFG`, `TPC3_EML_TPC_CFG`, and `KERNEL_TENSOR_0` through `KERNEL_TENSOR_14` definitions.
- The opening of `GAUDI_BLOCKS_H_` is outside this chunk. This chunk only shows its closing `#endif`.
- The semantic meaning of `MAX_OFFSET` versus `SECTION` is not defined in this chunk. Other generated headers, register-access helpers, or generator metadata are needed to confirm how consumers interpret these values.
- The missing visible `TPC7_EML_CS_SECTION` has no resolution within this file after line 4972 because the header closes at line 4974. Cross-checking the generator source or adjacent ASIC block headers would be needed to determine whether this is expected.
