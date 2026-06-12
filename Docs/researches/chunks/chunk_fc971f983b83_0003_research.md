# Chunk Research: chunk_fc971f983b83_0003

Source path: `sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/gaudi2_blocks_linux_driver.h`
Line range: 8834-13502

## Scope and Role

This chunk is part of an auto-generated Gaudi2 Linux-driver register block map. It contains preprocessor constants only: no C functions, structs, enums, or executable logic are defined in the visible range. The constants describe memory-mapped hardware block windows using a repeated three-macro contract:

- `mm..._BASE`: absolute block base address, emitted as an unsigned long long literal.
- `..._MAX_OFFSET`: maximum register offset expected within that block window.
- `..._SECTION`: size or stride-like section span used by address-map consumers.

The chunk starts in the middle of the `DCORE0_RTR2` router definitions and ends in the middle of `DCORE1_SRAM0` debug-counter definitions. Most of the range is a dense register inventory for `DCORE0` router/SRAM/EDMA/VDEC blocks and `DCORE1` TPC/HMMU/MME/SYNC/HIF/router/SRAM blocks.

## Visible APIs and Register-Map Surface

- `DCORE0_RTR2` tail entries at lines 8834-8844 complete the visible part of router 2 with `RTR_E2E_XACT_STAT`, `SPECIAL`, `DBG_ADDR`, and `DBG_ADDR_SPECIAL` constants.
- `DCORE0_RTR3` through `DCORE0_RTR7` define complete repeated router maps. Each router exposes control, H3, master-interface arbitration/debug/core/AXUSER/E2E-credit windows, address decoders, local router status counters for HBW/LBW read/write request/response paths, E2E counters, transaction statistics, special windows, and debug-address windows.
- `DCORE0_SRAM0` through `DCORE0_SRAM7` define SRAM bank and SRAM-router windows plus debug-counter windows for north/south/local HBW/LBW counters and HBW/LBW request/response link-layer stat counters.
- `DCORE0_EDMA0` and `DCORE0_EDMA1` expose DMA queue-manager and core windows, including QM DCCM, ARC AUX, QMAN WR64 base address slots 0-15, secured/non-secured AXUSER, HBW/LBW debug windows, CGM, core context AXUSER/context, KDMA CGM, and EDMA master-interface windows.
- `DCORE0_DEC0`/`DCORE0_DEC1` and `DCORE0_VDEC0`/`DCORE0_VDEC1` expose video decode command/VSI/L2C windows, VDEC bridge control and MSIX/decoder AXUSER windows, VDEC control, and VDEC master-interface windows.
- `DCORE1_TPC0` through `DCORE1_TPC5` define TPC queue-manager, configuration, kernel tensor 0-15, kernel sync object, kernel config, QM tensor 0-15, QM sync object, QM config, config AXUSER/special, and TPC master-interface windows.
- `DCORE1_HMMU0` through `DCORE1_HMMU3` define MMU, STLB, scramble-output, and HMMU master-interface windows.
- `DCORE1_MME` is the largest visible family. It includes MME QM ARC DCCM/AUX/duplicate-engine/QMAN/AXUSER/debug/CGM windows, low/high control and tensor/AGU subwindows, SBTE/CTRL/LBW/QM-side blocks, ACC windows, writeback windows, and multiple MME master-interface maps.
- `DCORE1_SYNC_MNGR` defines synchronization manager object, global, global-special, and master-interface windows.
- `DCORE1_HIF0` through `DCORE1_HIF3` define host-interface base and special windows.
- `DCORE1_RTR0` through `DCORE1_RTR7` repeat the same router macro pattern seen for `DCORE0_RTR3` through `DCORE0_RTR7`.
- `DCORE1_SRAM0` begins at line 13471 and is only partially visible through `DCORE1_SRAM0_DBG_CNT_L_LBW_DBG_CNT_MAX_OFFSET` at line 13502.

## Control Flow

There is no runtime control flow in this chunk. These macros are compile-time constants consumed by code elsewhere in the driver, likely for register access, address-range validation, block enumeration, debug dumps, reset handling, or hardware error collection.

The implicit flow is address-map traversal: consumers select a hardware block macro family, add register offsets to the `mm..._BASE` value, and use `MAX_OFFSET`/`SECTION` metadata to bound or stride generated register ranges. Repeated block families imply that generic code can derive similar behavior for each instance by changing the DCORE/block/index prefix.

## State and Data Model

- The state represented here is hardware address state, not software state.
- Addresses progress in large aligned regions: visible `DCORE0` definitions cover roughly `0x4154E80` through `0x41F5E80`, then visible `DCORE1` definitions cover `0x4200000` through `0x4382600`.
- Most complete register windows follow a strict triplet shape: one `mm..._BASE`, one `..._MAX_OFFSET`, and one `..._SECTION`.
- Many replicated blocks are instance-indexed by suffixes such as `RTR0`-`RTR7`, `SRAM0`-`SRAM7`, `TPC0`-`TPC5`, `HMMU0`-`HMMU3`, `EDMA0`-`EDMA1`, and `VDEC0`-`VDEC1`.
- Common section values carry recurring meaning across families: `0xE800` for standard block windows, `0x1800` for many special windows, `0x8000` for wide replicated/debug/QMAN windows, `0x2000`/`0x2800` for master-interface arbitration and E2E-credit regions, and larger family-specific spans such as MME and sync-manager object regions.

## Dependencies

- This header depends on the include guard and generated-file contract established earlier in the file. It is not self-describing beyond macro names and numeric constants.
- Consumers depend on exact macro spellings. There are no typed wrappers, namespace boundaries, or compile-time validation around these constants.
- The block names encode Gaudi2 hardware concepts: DCORE, TPC, MME, HMMU, EDMA, VDEC, SRAM, router, sync manager, HIF, AXUSER, QMAN, ARC AUX/DCCM, HBW/LBW, CGM, and special/debug windows.
- Correct interpretation depends on other generated register headers that define register offsets inside these base windows, and on driver code that maps these physical/MMIO addresses into accessible regions.
- Because this is generated, the authoritative source is likely outside the repository or outside this header; manual edits would be fragile and should be avoided.

## Risks and Invariants

- The chunk starts and ends mid-family. `DCORE0_RTR2` is missing its earlier base/status entries from this chunk, and `DCORE1_SRAM0` is missing the remainder of its debug-counter entries. Any per-family analysis must merge adjacent chunks before claiming completeness.
- Macro triplets are only conventionally paired. A typo in one macro name can silently create an unmatched constant while leaving the compiler satisfied if no consumer references the missing spelling.
- The visible `DCORE1_TPC0`-`DCORE1_TPC5` blocks repeat `DCORE1_TPC*_QM_SPECIAL_SECTION` immediately after `DCORE1_TPC*_CFG_KERNEL_TENSOR_0_MAX_OFFSET`, where the surrounding pattern would suggest a `DCORE1_TPC*_CFG_KERNEL_TENSOR_0_SECTION` name. This same duplicate-section pattern also appears earlier for `DCORE0_TPC*`, so it may be generator behavior, but it is a visible maintenance risk for any consumer expecting full `BASE`/`MAX_OFFSET`/`SECTION` triplets for tensor 0.
- Numeric literals use `ull`. Consumers storing these in narrower integer types risk truncation, especially as addresses move above 32-bit ranges in later hardware generations.
- Repeated families are easy to process incorrectly with ad hoc string matching. For example, `MME` contains deeply nested names such as `CTRL_LO_ARCH_AGU_*`, while router and master-interface blocks use shorter repeated names.
- `MAX_OFFSET` and `SECTION` are not always equal and should not be treated as interchangeable. Some windows have a small local `MAX_OFFSET` but a much larger `SECTION`, while others have wide debug or object ranges.
- Duplicate macro names in generated headers can be benign if values match, but they still hide missing expected macros and may defeat tools that assume one define per logical register-map item.

## Unresolved Cross-Chunk References

- The preceding chunk is needed to complete the beginning of `DCORE0_RTR2`, including its base router and transaction-stat definitions before line 8834.
- The following chunk is needed to complete `DCORE1_SRAM0` and likely the remaining `DCORE1_SRAM` instances and later DCORE address-map families.
- Driver call sites that consume these macros are outside this header. This chunk does not show how `BASE`, `MAX_OFFSET`, or `SECTION` are used for MMIO reads/writes, debugfs dumps, reset sequencing, or error reporting.
- Other generated headers are needed to map offsets within these base windows to concrete register names and bitfields.
- The generator source or hardware register database is not visible here, so repeated anomalies such as the TPC tensor-0 section-name omission cannot be classified as intended ABI, generator quirk, or bug from this chunk alone.
