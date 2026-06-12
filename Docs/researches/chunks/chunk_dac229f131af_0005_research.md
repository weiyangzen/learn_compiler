# Chunk Research: chunk_dac229f131af_0005

Source path: `sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/gaudi2_blocks_linux_driver.h`
Line range: 18089-22768

## Scope

This chunk is a middle slice of the auto-generated Gaudi2 block-address header. The file header says it is auto-generated and should not be edited manually. The requested range contains only preprocessor `#define` constants; there are no C types, functions, declarations, inline helpers, conditionals, or executable statements in this chunk.

The visible constants describe memory-mapped hardware block windows by repeating a three-macro pattern:

- `mm<block>_BASE`: 64-bit base address literal with `ull` suffix.
- `<block>_MAX_OFFSET`: maximum offset accepted within that block window.
- `<block>_SECTION`: section/span value used by generated register access metadata.

The chunk starts inside the `DCORE2_EDMA0` block. Line 18089 contains `DCORE2_EDMA0_QM_QMAN_WR64_BASE_ADDR13_MAX_OFFSET`, while the matching `mmDCORE2_EDMA0_QM_QMAN_WR64_BASE_ADDR13_BASE` is immediately before the chunk at line 18088. The chunk ends inside the `PSOC_ARC0_MSTR_IF` block at `mmPSOC_ARC0_MSTR_IF_DBG_HBW_BASE`; the corresponding `MAX_OFFSET` and `SECTION` macros are after the chunk.

## APIs And Data Defined

This header exposes compile-time register block address constants to the Gaudi2 driver through `gaudi2_regs.h`, which includes `gaudi2_blocks_linux_driver.h`. These macros are the API: downstream code uses them as constants for CPU/QMAN DCCM mapping, security protection-block lists, and register block calculations.

The requested range contains 1,560 visible `mm..._BASE` macros, plus matching `MAX_OFFSET` and `SECTION` macros for all complete triples. Visible base addresses run from `0x45CA970ull` through `0x4C5AB00ull`.

Major visible block families:

- `DCORE2`: tail of `EDMA0`, full `EDMA1`, decoder/video decoder windows for `DEC0`, `VDEC0`, `DEC1`, and `VDEC1`.
- `DCORE3`: `TPC0` through `TPC5`, `HMMU0` through `HMMU3`, a large `MME` region, sync manager, `HIF0` through `HIF3`, routers `RTR0` through `RTR7`, SRAM banks `SRAM0` through `SRAM7`, `EDMA0`, `EDMA1`, and decoder/video decoder windows.
- Top-level system blocks: `GIC`, PCIe wrapper/DBI/core/AUX/PHY/MSI/ELBI/MSTR/LBW/MSIX windows, and the beginning of PSOC peripheral and ARC0 windows.

Repeated sub-block patterns are significant:

- QMAN-related blocks expose `QM_DCCM`, `QM_ARC_AUX`, `QM`, `QM_QMAN_WR64_BASE_ADDR0..15`, secured/non-secured AXUSER, debug, CGM, and special windows for EDMA and TPC units.
- TPC configuration blocks expose `CFG_KERNEL_TENSOR_0..15`, `CFG_QM_TENSOR_0..15`, kernel/QM sync object, AXUSER, and special windows.
- Router and MSTR_IF blocks expose shared/private HBW/LBW request routing, end-to-end credit, AXUSER, debug HBW/LBW, core HBW/LBW, and special windows.
- SRAM blocks expose bank, router, and debug counter windows, including HBW/LBW request/response counter windows.

## Control Flow

There is no local control flow. All behavior is indirect through macro expansion in other driver translation units.

Observed consumers include:

- `sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/gaudi2_regs.h`, which includes this header as part of the Gaudi2 register-definition umbrella.
- `sources/linux/drivers/accel/habanalabs/gaudi2/gaudi2.c`, where `mmDCORE3_TPC0_QM_DCCM_BASE` and neighboring TPC/EDMA QMAN DCCM constants populate CPU ID to DCCM base mappings.
- `sources/linux/drivers/accel/habanalabs/gaudi2/gaudi2_security.c`, where PSOC and PCIe block base macros from this chunk are placed into protection-block arrays such as `gaudi2_pb_psoc` and `gaudi2_pb_pcie`.

Runtime control flow therefore happens in the consumers: driver initialization, security setup, register access, and hardware block mapping code selects these macro values at compile time and uses them as addresses. This chunk itself cannot branch, validate, or recover from incorrect values.

## State And Data Effects

The chunk defines no mutable state. It does not allocate storage, emit symbols, register callbacks, or perform I/O.

The constants affect driver state indirectly wherever they are used to:

- build CPU/QMAN ARC DCCM address tables;
- enumerate protected hardware blocks;
- compute base-plus-offset register addresses;
- constrain register windows using `MAX_OFFSET` or `SECTION` metadata;
- identify debug, AXUSER, special, SRAM, PCIe, PSOC, decoder, DMA, TPC, MME, router, and sync-manager block regions.

Correct operation depends on the generated triples staying aligned. For a given block, `mm..._BASE`, `..._MAX_OFFSET`, and `..._SECTION` describe one logical address window; consumers may assume that naming and values are coherent without runtime checking.

## Dependencies

The chunk depends on C preprocessor macro semantics only. It has no local includes, typedefs, structs, enums, or function dependencies.

External dependency relationships visible from the repository:

- `gaudi2_regs.h` is the aggregation point that makes these block macros available alongside register-specific headers.
- Gaudi2 driver code depends on these names matching the generated ASIC register naming scheme. Examples from this range include `mmDCORE2_EDMA1_QM_DCCM_BASE`, `mmDCORE3_TPC0_QM_DCCM_BASE`, `mmPCIE_WRAP_BASE`, and `mmPSOC_ARC0_CFG_BASE`.
- Security code depends on top-level block base macros for protection-block lists; if a base macro is wrong or missing, the wrong block may be secured or left unsecured.
- CPU mapping code depends on DCORE/TPC/EDMA QMAN DCCM base constants preserving the hardware ordering implied by CPU IDs.

## Risks And Invariants

- The file is auto-generated. Manual edits risk drifting from the hardware register database and from sibling generated register headers.
- Chunk boundaries split logical triples: the first visible lines lack their matching `BASE` macro inside the chunk, and the last visible `BASE` macro lacks its `MAX_OFFSET` and `SECTION` inside the chunk.
- The macro namespace is flat. A duplicate or renamed macro can silently change compile-time address selection or cause broad build failures.
- Many block families are repetitive with fixed strides. A single shifted address, copied section value, or off-by-one tensor/QMAN index can misdirect register access while still compiling cleanly.
- Address literals use 64-bit `ull` suffixes. Reformatting tools or generators must preserve unsigned width so large addresses remain type-safe on all supported build targets.
- Security-sensitive arrays consume some of these values. Incorrect PSOC or PCIe block bases can weaken protection-block configuration or block legitimate register access.
- The `MAX_OFFSET` and `SECTION` values are not uniformly identical; for example, some special, debug, AXUSER, and QMAN WR64 entries use different spans. Consumers must not infer all block sizes from family name alone.

## Unresolved Cross-Chunk References

- The beginning of `DCORE2_EDMA0` is before this range, including the `BASE` macro for `QMAN_WR64_BASE_ADDR13`.
- The completion of `PSOC_ARC0_MSTR_IF_DBG_HBW` and later PSOC ARC0/ARC1/JT/SMI blocks is after this range.
- The generator or source register database that produced this header is not visible in this chunk.
- Most direct consumers of the macros are outside this range; this chunk shows constants but not the register access helpers, security programming logic, or initialization paths that use them.
- Sibling generated headers included by `gaudi2_regs.h` define register offsets inside these blocks and must be consulted to verify base-plus-offset use.
