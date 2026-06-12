# Chunk Research: chunk_246dc66af4b7_0004

Source path: `sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/gaudi2_blocks_linux_driver.h`

Line range: 13503-18088

## Scope

This chunk is a generated-style Gaudi2 ASIC register block map expressed entirely as C preprocessor macros. It defines base addresses, maximum offsets, and section sizes for a contiguous portion of the Linux driver register aperture. The range starts in the middle of the `DCORE1_SRAM0_DBG_CNT_*` table and ends in the middle of the `DCORE2_EDMA0_QM_QMAN_WR64_BASE_ADDR*` table, so both boundaries depend on neighboring chunks for complete per-block coverage.

The public surface in this chunk is the macro namespace itself. Macros with `mm..._BASE` names expose 64-bit MMIO base addresses using `ull` constants. Matching non-`mm` macros expose `_MAX_OFFSET` and `_SECTION` constants. Downstream driver code can combine these constants with generated register offsets, range iterators, block allowlists, debug dumps, reset logic, address decoders, or protection/firewall tables.

## Visible Register Block Coverage

The chunk covers the tail of DCORE1 SRAM0 debug counters, then DCORE1 SRAM1-SRAM7, EDMA0-EDMA1, decoder/video-decoder blocks, and a large DCORE2 region:

| Lines | Visible prefix | Notes |
| --- | --- | --- |
| 13503-13948 | `DCORE1_SRAM0` through `DCORE1_SRAM7` | SRAM bank, router, debug counter, low-level-stat counter, and special ranges. SRAM0 is partial at the start. |
| 13951-14200 | `DCORE1_EDMA0`, `DCORE1_EDMA1` | EDMA queue manager, ARC, WR64 base-address windows, AXUSER, debug, CGM, and master-interface ranges. |
| 14203-14338 | `DCORE1_DEC0`, `DCORE1_VDEC0`, `DCORE1_DEC1`, `DCORE1_VDEC1` | Decoder command/L2C and video decoder bridge/control/master-interface ranges. |
| 14341-15706 | `DCORE2_TPC0` through `DCORE2_TPC5` | TPC queue-manager/config/master-interface blocks, including kernel and QM tensor windows 0-15, sync-object windows, AXUSER, debug, CGM, and WR64 base-address windows. |
| 15709-15910 | `DCORE2_HMMU0` through `DCORE2_HMMU3` | HMMU MMU, STLB, scramble output, and master-interface ranges. |
| 15913-16624 | `DCORE2_MME_*` | Large MME map: QM ARC/DCCM/AUX/dup/acp engines, MME queue manager, low/high control windows, shadow register sets, EU BIST, SBTE0-3, ACC, writeback, and master-interface windows. |
| 16627-16666 | `DCORE2_SYNC_MNGR_*` | Sync manager object range, global range, and master-interface ranges. |
| 16669-16690 | `DCORE2_HIF0` through `DCORE2_HIF3` | HIF base and special ranges. |
| 16693-17554 | `DCORE2_RTR0` through `DCORE2_RTR7` | Router control, H3, master-interface, address decoder, low-level stat, MFIFO, transaction stat, special, and debug-address ranges. |
| 17557-18034 | `DCORE2_SRAM0` through `DCORE2_SRAM7` | SRAM bank/router/debug-counter and low-level-stat-counter ranges. |
| 18037-18088 | `DCORE2_EDMA0` | Begins EDMA0 QM block and reaches WR64 base address 13; the EDMA0 block is incomplete in this chunk. |

## Macro API Shape

Most register subregions follow this triplet pattern:

```c
#define mm<block>_<subregion>_BASE <absolute-address>ull
#define <block>_<subregion>_MAX_OFFSET <window-limit>
#define <block>_<subregion>_SECTION <section-span>
```

The `mm` prefix is applied only to base address constants. The `MAX_OFFSET` and `SECTION` constants use the same logical block/subregion name without the `mm` prefix. This convention is consistent across DCORE1 SRAM/EDMA/VDEC, DCORE2 TPC/HMMU/MME/router/SRAM/EDMA blocks visible here.

Common subregion patterns include:

- `*_SPECIAL`: special register windows, commonly based at offsets ending in `E80`, often with `MAX_OFFSET 0x1800`.
- `*_MSTR_IF_*`: master-interface windows split by shared/private, HBW/LBW, E2E credit, AXUSER, debug, and core HBW/LBW paths.
- `*_QMAN_WR64_BASE_ADDR0` through `*_QMAN_WR64_BASE_ADDR15`: queue-manager 64-bit write base-address windows, spaced by 8 bytes.
- `*_CFG_KERNEL_TENSOR_0` through `*_CFG_KERNEL_TENSOR_15` and `*_CFG_QM_TENSOR_0` through `*_CFG_QM_TENSOR_15`: TPC tensor configuration windows.
- `*_DBG_CNT_*` and `*_LL_STAT*`: debug counter and low-level-stat counter ranges for HBW/LBW read/write request/response traffic.

## Control Flow

There is no executable control flow in this chunk. The only compile-time behavior is macro substitution by the C preprocessor. Runtime effects are indirect: code elsewhere may use these constants to calculate MMIO addresses, validate register offsets, iterate address ranges, or configure access permissions. Any ordering or sequencing semantics are therefore imposed by consumers outside this chunk, not by the header itself.

The address layout is nevertheless highly structured. DCORE1 SRAM instances progress in regular `0x8000` address steps. DCORE2 TPC instances progress in regular `0x10000` address steps from `0x4400000` through `0x445CE80`. DCORE2 HMMUs use `0x10000` spacing. DCORE2 routers use `0x8000` spacing. DCORE2 SRAM instances use `0x8000` spacing. These repeated strides are useful for generated consumers, but this chunk exposes each instance as a separate macro rather than as a computed formula.

## State Model

The state represented here is static hardware address-map state, not mutable C data. Each macro encodes one of:

- An absolute MMIO base address for a hardware block or sub-block.
- A maximum offset used to bound accesses relative to that block.
- A section size used to describe the span of a block in a larger aperture or table.

The values imply hardware-visible state groups: queue-manager DCCM/ARC state, TPC kernel/QM tensor descriptors and sync objects, MME shadow/control state, router transaction/stat counters, HMMU/STLB state, sync manager objects, HIF ranges, and SRAM debug/stat counters. Mutability and synchronization are governed by the hardware and by driver code that reads or writes these addresses.

## Dependencies

This chunk depends on the surrounding generated header contract:

- The macro naming scheme must match generated register definitions and driver consumers that expect `mm..._BASE`, `_MAX_OFFSET`, and `_SECTION` names.
- Consumers must include this header before using the constants; no local includes or type definitions are visible in this chunk.
- The `ull` suffix assumes consumers treat base addresses as unsigned 64-bit-capable constants.
- The constants must agree with other Gaudi2 ASIC register headers, address decoder logic, firmware-facing tables, debugfs/reg-dump code, and any allowlist/protection logic that uses block sections.

No functions, structs, enums, or local helper macros are defined in this range.

## Risks and Anomalies

- The chunk begins with `DCORE1_SRAM0_DBG_CNT_L_LBW_DBG_CNT_SECTION` at line 13503, while the corresponding `mm...BASE` and `_MAX_OFFSET` for that specific subregion are outside this chunk. A merged report must recover that context from the previous chunk.
- The chunk ends at `mmDCORE2_EDMA0_QM_QMAN_WR64_BASE_ADDR13_BASE` on line 18088 without the matching `_MAX_OFFSET` and `_SECTION`, and without the rest of EDMA0. A merged report must recover that context from the next chunk.
- Six duplicate macro definitions are visible for `DCORE2_TPC{0..5}_QM_SPECIAL_SECTION`. In each case the value is repeated as `0x1800` immediately after `*_CFG_KERNEL_TENSOR_0_MAX_OFFSET`, while an earlier definition already follows `*_QM_SPECIAL_MAX_OFFSET`. Because the value is identical, this is likely a generator artifact rather than a functional conflict, but duplicate macro definitions can still trigger compiler warnings if warning policy changes.
- The file relies on thousands of hand-unfriendly numeric constants. Any single wrong generated address, offset, suffix, or instance number would compile cleanly but misdirect MMIO accesses.
- Several logical windows intentionally overlap or share base addresses, such as TPC `CFG_KERNEL_TENSOR_0_BASE` and `CFG_BASE` both starting at the same address for each TPC. Consumers must understand whether a macro names a broad block, a nested subwindow, or an alias.
- Some section sizes are much larger than the nearby max offsets, and some are unusual (`0x13180`, `0x23180`, `0xA180`, `0xB180`, `0x1E000`). These may be correct aperture spans, but range-checking code must use the intended field, not infer size from adjacent address deltas.

## Unresolved Cross-Chunk References

- Complete `DCORE1_SRAM0` coverage requires the preceding chunk because this range starts after several SRAM0 debug-counter definitions.
- Complete `DCORE2_EDMA0` coverage requires the following chunk because this range stops inside the WR64 base-address table.
- Whole-file consumers may group these macros with definitions before and after this range for other DCORE0/DCORE1/DCORE2/DCORE3 blocks; the repeated patterns here should be reconciled with those neighboring chunks before drawing conclusions about global topology.
- The generation source for this header is not visible in this chunk. Any durable fix for duplicate or suspicious values should likely be made in the generator or upstream register database, not by editing only this generated header.
