# Chunk Research: chunk_0b4a11bcde71_0001

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma/sdma_4_4_0_offset.h`
Line range: 1-2438

## Scope

This chunk is the first part of an AMDGPU generated register-offset header for SDMA 4.4.0 hardware. It contains the file license, include guard, two complete SDMA instance address blocks, and the start of the third SDMA instance address block:

- Lines 1-24 contain the AMD copyright/MIT-style license text and `_sdma_4_4_0_OFFSET_HEADER` include guard.
- Lines 27-1070 define the complete `sdma0_sdma0dec` address block, documented with base address `0x4980`.
- Lines 1073-2108 define the complete `sdma0_sdma1dec` address block, documented with base address `0x6180`.
- Lines 2111-2438 define the beginning of the `sdma0_sdma2dec` address block, documented with base address `0x78000`, through `regSDMA2_PAGE_MIDCMD_DATA9_BASE_IDX`.

The chunk is macro-only. It declares no C functions, structs, enums, storage, or executable logic.

## APIs And Macros

The public surface is a set of preprocessor constants consumed by AMDGPU driver code:

- `regSDMA0_*`, `regSDMA1_*`, and `regSDMA2_*` constants name MMIO register offsets for SDMA instances 0, 1, and 2.
- Every visible register offset has a paired `*_BASE_IDX` macro. All visible `*_BASE_IDX` values in this chunk are `0`.
- Global/common SDMA power-gating macros appear only in the SDMA0 block: `regSDMA_POWER_GATING`, `regSDMA_PGFSM_CONFIG`, `regSDMA_PGFSM_WRITE`, and `regSDMA_PGFSM_READ`.
- Per-instance correctable-error configuration macros appear as `regCC_SDMA0_EDC_CONFIG`, `regCC_SDMA1_EDC_CONFIG`, and `regCC_SDMA2_EDC_CONFIG`.

The visible register families include SDMA microcode upload and metadata registers (`UCODE_ADDR`, `UCODE_DATA`, `UCODE_CHECKSUM`, `ID`, `VERSION`), control and clocking (`POWER_CNTL`, `CLK_CTRL`, `CNTL`, `FREEZE`, `PHASE*_QUANTUM`), status and diagnostics (`STATUS*_REG`, `ERROR_LOG`, `RAS_STATUS`, `EDC_COUNTER`, `EDC_COUNTER2`, `PERFCNT_*`), address translation/cache support (`GB_ADDR_CONFIG`, `UTCL1_*`, `PHYSICAL_ADDR_*`), and command processor contexts.

The command-context macro sets are highly regular:

- `GFX_*` registers start at `regSDMA0_GFX_RB_CNTL` line 189, `regSDMA1_GFX_RB_CNTL` line 1227, and `regSDMA2_GFX_RB_CNTL` line 2265.
- `PAGE_*` registers start at `regSDMA0_PAGE_RB_CNTL` line 279, `regSDMA1_PAGE_RB_CNTL` line 1317, and `regSDMA2_PAGE_RB_CNTL` line 2355.
- `RLC0_*` through `RLC7_*` are fully present for SDMA0 and SDMA1. Each RLC queue block contains ring-buffer control/base/read-pointer/write-pointer registers, IB control/base/size registers, context status and doorbell registers, status/log/watermark registers, CSA address registers, preempt/minor pointer registers, and `MIDCMD_DATA*`/`MIDCMD_CNTL` registers.

## Control Flow

There is no runtime control flow in this header. The only compile-time control flow is the include guard:

- If `_sdma_4_4_0_OFFSET_HEADER` is not defined, the macro definitions are made available.
- If it is already defined, the preprocessor suppresses the whole header body.

Runtime behavior is introduced by consumers. The direct in-tree consumer found for this header is `sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v4_4.c`, which includes both this offset header and `sdma_4_4_0_sh_mask.h`. That driver uses these constants with `RREG32`, `WREG32`, `SOC15_REG_ENTRY`, and helper logic such as `sdma_v4_4_get_reg_offset()`.

## State And Data Model

The state represented here is static hardware register layout, not mutable software state. The numeric values are register offsets:

- SDMA0 offsets begin at `0x0000` for `regSDMA0_UCODE_ADDR`.
- SDMA1 offsets mirror the SDMA0 layout with a `0x0600` offset. For example, SDMA0 `GFX_RB_CNTL` is `0x0080`, while SDMA1 `GFX_RB_CNTL` is `0x0680`.
- SDMA2 starts much farther away at `0x1cda0`, matching the SDMA2 offset constant used by the v4.4 driver.

The first 2438 lines contain 2403 `#define` lines: 1032 SDMA0-prefixed definitions, 1032 SDMA1-prefixed definitions, 324 SDMA2-prefixed definitions, 8 global `regSDMA_*` definitions, and 6 `regCC_*` definitions. The count includes paired offset and base-index macros.

The layout is generated and pattern-based. For full SDMA0 and SDMA1 blocks, each context family uses fixed relative spacing: `GFX`, `PAGE`, and `RLC0` through `RLC7` each carry the same conceptual fields with instance-specific numeric offsets. SDMA2 follows the same pattern through the visible part of its `PAGE_*` block, but the chunk boundary interrupts it.

## Dependencies

- This header depends only on the C preprocessor. It does not include other headers.
- Meaningful register-field interpretation depends on the sibling mask/shift header `sdma/sdma_4_4_0_sh_mask.h`; this offset header identifies registers, while the mask header identifies fields inside them.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v4_4.c` is the visible direct consumer. It includes this file at line 24 and uses SDMA0 offsets with instance deltas such as `SDMA1_REG_OFFSET 0x600` and `SDMA2_REG_OFFSET 0x1cda0`.
- Register access depends on the broader AMDGPU/SOC15 infrastructure: `adev->reg_offset[...]`, `SOC15_REG_ENTRY`, `RREG32`, and `WREG32`.
- The generated macro names must remain synchronized with AMD hardware register databases and with any generated `mm...` aliases or field masks used elsewhere in the AMDGPU driver tree.

## Risks

- Manual edits are high risk. These constants are hardware ABI data: an incorrect offset can redirect MMIO reads or writes to the wrong register, causing failed initialization, incorrect RAS accounting, broken command submission, or hangs.
- The regular layout encourages arithmetic reuse. In `sdma_v4_4.c`, the helper is documented as using SDMA0 offsets to calculate all SDMA instance offsets. If a caller mixes already instance-adjusted macros such as `regSDMA1_*` with an added instance delta, the resulting address would be double-offset.
- SDMA2 is incomplete in this chunk. Any analysis or transformation that assumes all visible instances are complete would be wrong for line range 1-2438.
- `regSDMA_POWER_GATING` and `regSDMA_PGFSM_*` are not instance-prefixed even though they appear in the SDMA0 block. Automated grouping by prefix may misclassify these as missing for SDMA1/SDMA2 or as unrelated globals.
- The header contains only offsets, not access semantics. Read-only, write-only, write-one-to-clear, polling, and reset behavior must be learned from hardware documentation, field masks, and driver usage.
- The `BASE_IDX` values are all `0` in this chunk. Code generators or consumers should not hard-code that assumption for other generated ASIC headers without checking them.

## Unresolved Cross-Chunk References

- Lines 2439-4850 continue the same source file in `chunk_d567616f0b44_0002`; the visible SDMA2 `PAGE_MIDCMD_*` sequence ends at `DATA9_BASE_IDX` in this chunk, so the rest of that sequence and later SDMA2 RLC queue blocks are outside this report.
- Lines 4851-5224 continue in `chunk_f44d1de52a97_0003`; later SDMA instance data and the final `#endif` are outside this chunk.
- Field names referenced by consumers, such as RAS counter bitfields for `EDC_COUNTER` and `EDC_COUNTER2`, are not defined here and must be resolved through `sdma_4_4_0_sh_mask.h`.
- The hardware meaning of each register family is only inferable from names and consumer use in this chunk; authoritative semantics require the generated mask header, the SDMA v4.4 driver, and hardware documentation.
