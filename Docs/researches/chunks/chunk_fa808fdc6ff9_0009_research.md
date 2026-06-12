# Chunk Research: chunk_fa808fdc6ff9_0009

Source path: `sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/gaudi2_blocks_linux_driver.h`
Line range: 37760-42845

## Scope

This chunk is a generated-style register block map for the Gaudi2 Linux driver. It contains 5,086 `#define` entries and no functions, structs, enums, conditionals, or executable control flow. The visible API surface is a set of preprocessor constants that name memory-mapped hardware blocks and describe each block with a base address, maximum offset, and section size.

## APIs And Exports

The chunk exports compile-time macros following a consistent naming contract:

- `mm<block>_BASE`: absolute MMIO base address as an unsigned long long literal, for example `mmNIC9_QM0_BASE 0x589A000ull` and `mmDCORE2_EDMA1_QM_ARC_RTT_BASE 0x65D9000ull`.
- `<block>_MAX_OFFSET`: maximum register offset or access span associated with the block.
- `<block>_SECTION`: generated section span used to describe the address-map interval before the next block or special window.

The exported macro families visible in this chunk include:

- NIC9 blocks from the tail of `NIC9_QM_ARC_AUX0` through `NIC9_QM0`, `NIC9_QPC0`, `NIC9_UMR1_*`, `NIC9_QM*`, `NIC9_QPC1`, `NIC9_TMR`, RX/TX blocks, master interface, SERDES, PHY, PRT9 MAC, and NIC9 MAC channel/stat/FEC blocks.
- Full NIC10 address-map coverage for `UMR0_*`, `QM*`, `QPC*`, `UMR1_*`, timer, RX/TX, master interface, SERDES, PHY, PRT10 MAC, and NIC10 MAC blocks.
- Full NIC11 address-map coverage for the same NIC10-style families, ending at NIC11 MAC channel auto-negotiation blocks.
- DCORE0 and DCORE1 debug/trace register coverage, including ROM table, four HMMUs, MME control/SBTE/ACC debug blocks, SM debug blocks, XFT/TFT/RTR/MIF funnels, EDMA0/1 debug blocks, and VDEC0/1 debug blocks.
- DCORE2 debug/trace register coverage from ROM table through HMMUs, MME, SM, funnels, EDMA0/1, VDEC0, and the first `DCORE2_VDEC1_CS_ROM_TBL` macros at the chunk end.

## Control Flow

There is no runtime control flow in this slice. Its effect is entirely through C preprocessing: including this header makes these numeric constants available to driver code that calculates MMIO addresses, validates offsets, builds block metadata tables, or emits debug/register dumps.

The ordering of definitions is nevertheless meaningful as data flow: the macros are laid out in ascending hardware address order. Consumers may rely on the naming and value consistency across NIC instances and DCORE instances rather than on any code-level sequencing inside this header.

## State Model

This chunk defines static hardware address-map state. It does not allocate or mutate software state.

Important state patterns visible here:

- NIC instances use repeated address windows. NIC9 starts in the `0x589A000` range, NIC10 in the `0x5900000` to `0x596F800` range, and NIC11 in the `0x5980000` to `0x59EF800` range.
- Queue manager and QPC blocks expose many per-doorbell or per-fifo address constants. For example `QMAN_WR64_BASE_ADDR0..15`, `DBFIFO0..29_CI_UPD_ADDR`, `DBFIFOSECUR_CI_UPD_ADDR`, and `DBFIFOPRIVIL_CI_UPD_ADDR`.
- UMR blocks repeat indexed subwindows `0..14`, each with unsecure doorbells, completion queue consumer indexes, and a special region.
- RXE blocks expose mirrored `RXE0` and `RXE1` macro sets, with base, CQ, IB, LBW/PKT/CFG AXUSER, EU, parser, WQ, WQE, and special AXUSER regions.
- DCORE debug blocks repeat across DCORE0, DCORE1, and DCORE2 with a fixed internal pattern: ROM table, HMMU debug fabric, MME debug fabric, SM debug fabric, funnel routers, EDMA debug, and VDEC debug.

## Dependencies

The chunk depends only on the C preprocessor and the larger generated header context. There are no local includes or type dependencies in the slice.

External consumers are expected elsewhere in the driver tree. Likely consumers are Gaudi2 register access, initialization, debug, and dump code that include this header and reference `mm..._BASE` constants or the companion `_MAX_OFFSET`/`_SECTION` macros. Because these are preprocessor symbols, the dependency contract is textual: renaming or removing any macro can break compile-time references outside this file.

## Risks

- Address-map correctness is hardware-critical. A wrong base address or section size can direct MMIO accesses to the wrong Gaudi2 block.
- The macro names are highly repetitive. Manual edits are risky because adjacent NIC or DCORE instances differ mostly by numeric instance id and address range.
- Some `_SECTION` values are much larger than the matching `_MAX_OFFSET`, such as NIC doorbell/update windows and MAC statistic subregions. This may be intentional generated spacing, but consumers must not assume `_SECTION == _MAX_OFFSET`.
- The chunk starts and ends mid-family. Any automated merge or review must preserve continuity with neighboring chunks to avoid dropping the leading `NIC9_QM_ARC_AUX0_SPECIAL_BASE` context or the remaining `DCORE2_VDEC1` definitions.
- The map contains security/privilege-sensitive names such as `SECUR`, `PRIVIL`, `SECURED`, and `NONSECURED`. Misusing these addresses in consumer code could cross intended access domains.

## Unresolved Cross-Chunk References

- The first visible lines are only `NIC9_QM_ARC_AUX0_SPECIAL_MAX_OFFSET` and `_SECTION`; the corresponding `mmNIC9_QM_ARC_AUX0_SPECIAL_BASE` and earlier `NIC9_QM_ARC_AUX0` definitions are in the previous chunk.
- NIC9 coverage in this slice does not include the beginning of NIC9; it begins after earlier NIC9 queue-manager ARC/DCCM/AUX definitions.
- The chunk ends after `DCORE2_VDEC1_CS_ROM_TBL_MAX_OFFSET` and before the corresponding `DCORE2_VDEC1_CS_ROM_TBL_SECTION` plus the rest of the DCORE2 VDEC1 block. The next chunk must complete that macro triplet.
- Whole-file consumers may expect the same generated pattern for DCORE3 and later hardware regions, but those are outside this slice.
