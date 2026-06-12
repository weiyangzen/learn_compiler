# Chunk Research: chunk_c33f0814d4b8_0002

Source path: `sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/gaudi2_blocks_linux_driver.h`  
Line range: 4333-8833

## Scope

This chunk is a generated Gaudi2 Linux-driver register block map. It contains 4,501 preprocessor `#define` lines, all describing hardware block base addresses, maximum register offsets, and address-space section sizes. There is no executable C control flow, no functions, and no local data structures; the chunk's API is the macro namespace exported to driver code through `gaudi2_regs.h`.

Each register block is represented as a triplet:

- `mm<block>_BASE`: 64-bit MMIO base address literal with `ull` suffix.
- `<block>_MAX_OFFSET`: maximum offset expected within the block.
- `<block>_SECTION`: section span or stride used by block-range logic.

The chunk starts in the middle of `DCORE2_TPC5` and ends in the middle of `DCORE0_RTR2`. Complete interpretation therefore depends on neighboring chunks.

## APIs And Macro Surface

The exported symbols in this range cover these macro families:

- Partial `DCORE2_TPC5` EML/TPC configuration and queue-manager space, from `mmDCORE2_TPC5_EML_TPC_CFG_KERNEL_TENSOR_3_BASE` at line 4333 through `mmDCORE2_TPC5_EML_CS_BASE` at line 4516.
- Full `DCORE3_TPC0` through `DCORE3_TPC5` EML TPC maps. Each block exposes ROM table, trace/debug components (`SPMU`, `ETF`, `STM`, `CTI`, `FUNNEL`, `BUSMON_*`), `QM_ARC_RTT`, EML config, kernel/QM tensor windows, sync-object windows, AXUSER/special regions, QM DCCM/ARCAUX, TPC QM WR64 base-address slots 0-15, debug/CGM/special regions, and EML CS.
- `DCORE0_TPC0` through `DCORE0_TPC6` QM/control-interface maps. These include QM DCCM, ARC AUX, QMAN WR64 base-address slots 0-15, AXUSER secured/nonsecured, debug HBW/LBW, CGM, core/special blocks, and master-interface regions for round-robin shared/private HBW/LBW, E2E credit, AXUSER, debug, core, and special.
- `DCORE0_HMMU0` through `DCORE0_HMMU3` maps for MMU, STLB, scramble output, and master-interface subregions.
- `DCORE0_MME` map for MME QM ARC/DCCM/AUX/duplicate-engine blocks, MME QM QMAN/AXUSER/debug/CGM/special, low/high MME control windows, EU BIST, MME control master interface, QM ARC ACP engine, SBTE0-SBTE4, accumulator, and writeback interfaces WB0/WB1.
- `DCORE0_SYNC_MNGR` map for sync-manager objects, global registers, and master-interface subregions.
- `DCORE0_HIF0` through `DCORE0_HIF3` base and special windows.
- `DCORE0_RTR0`, `DCORE0_RTR1`, and partial `DCORE0_RTR2` router maps for control, H3, master interface, address decoder, router status, transaction status, special, and debug-address windows.

The visible address ranges run from `0x2A410F0ull` at the chunk start to `0x4154700ull` at the chunk end. Major block starts include `DCORE3_TPC0` at `0x3000000ull`, `DCORE0_TPC0` at `0x4000000ull`, `DCORE0_HMMU0` at `0x4080000ull`, `DCORE0_MME` at `0x40C0000ull`, `DCORE0_SYNC_MNGR_OBJS` at `0x4100000ull`, `DCORE0_HIF0` at `0x4120000ull`, and `DCORE0_RTR0` at `0x4140000ull`.

## Control Flow

There is no runtime control flow in this chunk. Compile-time consumers include these macros by name and use them as constants for MMIO address calculations, register-range validation, debug dumping, or generated register tables.

The logical flow of the file is address ordered:

1. Finish the previous chunk's `DCORE2_TPC5` TPC EML/QM map.
2. Enumerate six `DCORE3_TPC*` EML TPC instances with a regular `0x200000` stride between TPC base ranges.
3. Switch to `DCORE0` blocks beginning with seven TPC QM/master-interface maps.
4. Enumerate four HMMU instances with `0x10000` spacing.
5. Define the larger `DCORE0_MME` complex, including repeated shadow-control and SBTE/writeback subpatterns.
6. Continue through sync manager, HIF, and router blocks.
7. Stop before completing `DCORE0_RTR2`; its `SPECIAL`, `DBG_ADDR`, and subsequent `DCORE0_RTR3` definitions are outside this requested slice.

## State And Data Model

The chunk is stateless at runtime. Its "state" is the compile-time register-address model encoded in the macro names and numeric constants.

Important structural patterns:

- TPC tensor windows use numbered `KERNEL_TENSOR_0..15` and `QM_TENSOR_0..15` subregions with consistent naming. The chunk begins at `DCORE2_TPC5` tensor 3, so tensor 0-2 for that block are defined before this range.
- QMAN WR64 base-address slots are exposed as `QMAN_WR64_BASE_ADDR0_BASE` through `...ADDR15_BASE`, usually spaced by 8 bytes and paired with broad `MAX_OFFSET`/`SECTION` values.
- Master-interface maps repeat `RR_SHRD_HBW`, `RR_PRVT_HBW`, `RR_SHRD_LBW`, `RR_PRVT_LBW`, `E2E_CRDT`, `AXUSER`, `DBG_HBW`, `DBG_LBW`, `CORE_HBW`, `CORE_LBW`, and `SPECIAL`.
- MME control state has low control registers plus high-control shadows `SHADOW_0` through `SHADOW_3`, each containing base-address, non-tensor, tensor A/B/COUT, AGU input, AGU COUT, and non-tensor-end regions.
- Router blocks repeat status groups for HBW/LBW read/write request/response, HBW MFIFO, E2E read/write, and RTR HBW/LBW/E2E transaction status.

The macro values are hardware ABI. Any consumer expects exact names and addresses, and no type checking exists beyond the C preprocessor and integer literal width.

## Dependencies

This header is included by `sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/gaudi2_regs.h`, making these macros part of the broader Gaudi2 ASIC register namespace.

The chunk depends on:

- The surrounding generated header for include guards, license comments, and adjacent block definitions.
- Driver code and generated register-access code that know the `mm..._BASE`, `..._MAX_OFFSET`, and `..._SECTION` naming convention.
- Hardware documentation or generation inputs that define the Gaudi2 DCORE/TPC/HMMU/MME/sync/HIF/router address map.
- Neighboring chunks for complete block coverage at both boundaries.

No local Linux APIs, kernel helpers, structs, functions, or external libraries are referenced directly in this line range.

## Risks And Edge Cases

- Manual edits are high risk because this is a generated hardware register map. A single wrong address, suffix, or macro name can misdirect MMIO accesses or break register dump/range logic.
- The requested chunk begins mid-block. `DCORE2_TPC5_EML_TPC_CFG_KERNEL_TENSOR_0_BASE` through tensor 2 and likely earlier `DCORE2_TPC5` regions are outside this range, so block completeness cannot be verified from this chunk alone.
- The requested chunk ends mid-block. `DCORE0_RTR2_SPECIAL_BASE`, `DCORE0_RTR2_DBG_ADDR_BASE`, `DCORE0_RTR2_DBG_ADDR_SPECIAL_BASE`, and `DCORE0_RTR3` start immediately after line 8833.
- Several blocks are generated from repeated templates. Copy/paste or generator defects can be hard to spot because most names differ only by dcore, TPC, HMMU, router, shadow, or slot index.
- Some `SECTION` values are much larger than the nearby `MAX_OFFSET`, and some special sections bridge to later address windows. Consumers must use the intended field semantics instead of assuming `SECTION == MAX_OFFSET` or exact block size.
- Macro names are globally visible preprocessor symbols. Collisions or partial redefinitions elsewhere would not be scoped by C namespaces.
- All addresses use unsigned long long literals. Consumers that narrow to 32-bit types or signed integers could truncate or miscompare ranges.

## Unresolved Cross-Chunk References

- Prior chunks define the beginning of `DCORE2_TPC5`, including tensor 0-2 and any pre-EML/QM regions needed to describe that block fully.
- Later chunks complete `DCORE0_RTR2` with special/debug-address windows and continue into `DCORE0_RTR3` and additional router/DCORE blocks.
- The generator source for this header is not visible in this chunk, so the origin of duplicated patterns, section sizing rules, and any intentional irregularities must be confirmed elsewhere.
- The actual read/write sites that consume these macros are outside this file slice; this chunk alone cannot prove which blocks are used for initialization, debugfs dumps, fault handling, or register allowlists.
- Bitfield-level register definitions are not present here. These block-level base addresses must be correlated with lower-level register offset headers to understand individual register semantics.
