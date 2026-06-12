# Chunk Research: chunk_b18f0dc1a7fd_0006

Source path: `sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/gaudi2_blocks_linux_driver.h`
Line range: 22769-27901

## Scope

This chunk is a middle slice of the generated Gaudi2 Linux-driver block register map header. It contains only preprocessor constants: 5,133 `#define` lines arranged as 1,711 register-block triplets. Each complete triplet has a `mm..._BASE` 64-bit physical/MMIO base address, a matching `..._MAX_OFFSET`, and a matching `..._SECTION`.

The requested range is not syntactically aligned with the register triplet structure. It starts after `mmPSOC_ARC0_MSTR_IF_DBG_HBW_BASE` was defined at line 22768, so lines 22769-22770 contain only that block's trailing max-offset and section constants. It ends at line 27901 with `mmNIC1_UMR1_0_UNSECURE_DOORBELL0_BASE`; that block's `MAX_OFFSET` and `SECTION` constants are in the following chunk.

## APIs And Data Defined

- The chunk defines macro constants for MMIO/register aperture discovery. These are compile-time APIs consumed by driver code or generated register access helpers; there are no C functions, structs, enums, or variables here.
- Macro naming follows the surrounding header convention:
  - `mm<block>_BASE` is an unsigned long long base literal, for example `mmPDMA0_QM_BASE 0x4C8A000ull`.
  - `<block>_MAX_OFFSET` describes the highest register offset span for that block.
  - `<block>_SECTION` describes the section/window size used by the generated address map.
- Major block families visible in this range include:
  - PSOC/JT/SMI/I2C/SVID control and master-interface windows from approximately `0x4C5AB00` through `0x4C7FE80`.
  - PDMA0 and PDMA1 queue-manager, ARC auxiliary/DCCM, DMA core, AXUSER, debug, CGM, special, and master-interface windows from `0x4C80000` through `0x4C9CE80`.
  - CPU CA53, CPU interface, timestamp, and CPU master-interface windows around `0x4CC0000`.
  - PMMU HBW/LBW/STLB and PMMU PLL windows around `0x4D00000`.
  - XBAR mid/edge windows and DCORE0-DCORE3 XBAR PLL/TS wrapper windows through the `0x4D4...` to `0x4F7...` ranges.
  - PCIe PMA windows `PCIE_PMA_0` through `PCIE_PMA_3`.
  - ROT0/ROT1 queue-manager and master-interface windows.
  - SFT0-SFT3 HBW/LBW router-interface windows, each with router control, debug, clock-gate, and AXUSER aperture constants.
  - ARC farm, scheduler, duplication, L2 cache, FAR, HBM, and master-interface windows around `0x4E81000` through `0x4EDE80`.
  - HBM0-HBM5 memory-controller, BIST, register-memory, special, and PHY windows from `0x5000000` through `0x52C0000`.
  - NIC0 user-mode-region, queue-manager, QPC, transport, MAC, PRT0, and NIC1 UMR/QM/QPC windows from `0x5400000` through the chunk-ending `0x54A0000`.

## Control Flow

There is no executable control flow in this chunk. All behavior is indirect: driver code that includes this header can select these macros while configuring register windows, issuing MMIO reads/writes, building debug dumps, validating address ranges, or mapping block-specific apertures.

The only "flow" visible in the data is the generated address-map ordering. Blocks are laid out in ascending address order, with repeated templates for master interfaces (`RR_SHRD_HBW`, `RR_PRVT_HBW`, `RR_SHRD_LBW`, `RR_PRVT_LBW`, `E2E_CRDT`, `AXUSER`, `DBG_HBW`, `DBG_LBW`, `CORE_HBW`, `CORE_LBW`, `SPECIAL`), queue managers (`QMAN_WR64_BASE_ADDR0..15`, AXUSER secured/nonsecured, debug, CGM, special), NIC UMR instances, and HBM channels.

## State And Data Effects

- The chunk has no runtime state and performs no reads, writes, locking, allocation, or error handling.
- Its constants affect runtime only when other code expands them into address arithmetic or register access calls.
- Correctness depends on each triplet remaining internally aligned: the macro stem before `_BASE`, `_MAX_OFFSET`, and `_SECTION` must identify the same hardware block.
- Several sections are intentionally larger than the adjacent max offset or continue into a special window; consumers should not infer simple contiguity solely from adjacent lines.

## Dependencies

- This chunk depends on the surrounding header context for include guards and for earlier/later pieces of split triplets. The visible lines alone are not a standalone C header fragment.
- Consumers depend on the `mm` prefix and `_BASE`/`_MAX_OFFSET`/`_SECTION` suffix conventions used throughout the Habanalabs Gaudi2 register headers.
- The literals use the `ull` suffix, so downstream code should treat base addresses as 64-bit-capable constants.
- Hardware meaning is external to this chunk: the register apertures correspond to Gaudi2 PSOC, PDMA, CPU, PMMU, DCORE/XBAR, PCIe, ROT, SFT, ARC, HBM, NIC, MAC, and PRT blocks. Detailed register fields are not present here.

## Risks And Invariants

- Boundary risk: line 22769 belongs to a register triplet whose base macro is just before the chunk, and line 27901 starts a register triplet whose max-offset and section are just after the chunk. Any chunk-local parser must handle incomplete edge records.
- Generated-map integrity is the main invariant. A single changed address, suffix, macro stem, or ordering point can mis-map MMIO accesses to the wrong hardware aperture.
- Repeated templates make copy/paste or generator drift hard to spot manually, especially in PDMA0/PDMA1, DCORE0-DCORE3, HBM0-HBM5, and NIC0/NIC1 blocks.
- Some block counts are large and patterned: the chunk includes 415 NIC0 base macros and 144 NIC1 base macros, plus repeated UMR doorbell/completion-queue definitions. Off-by-one instance generation would be easy to miss by visual review.
- The constants encode security-relevant apertures such as `AXUSER_SECURED`, `AXUSER_NONSECURED`, privileged doorbells, and PSOC security blocks. Incorrect definitions could route accesses with the wrong privilege/security attributes.
- `MAX_OFFSET` and `SECTION` values are not uniform; examples include `0x1000`, `0x1800`, `0x40000`, `0x140000`, and larger section spans such as HBM/NIC composite windows. Consumers should not hard-code a single window size.

## Unresolved Cross-Chunk References

- `mmPSOC_ARC0_MSTR_IF_DBG_HBW_BASE` is defined on line 22768, immediately before this chunk; only its `MAX_OFFSET` and `SECTION` constants are visible here.
- `mmNIC1_UMR1_0_UNSECURE_DOORBELL0_BASE` appears at line 27901, but its `MAX_OFFSET` and `SECTION` constants begin at lines 27902-27903 in the next chunk.
- NIC1 UMR1 definitions continue after this range, so this chunk does not cover the complete NIC1 address map.
- The include guard, file-level generation comments, and any consumers of these macros are outside this range.
- Field-level register definitions, accessors, and validation tests for these base windows are not visible in this chunk.
