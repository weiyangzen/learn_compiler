# Chunk Research: chunk_25537345f31a_0043

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`  
Line range: 103732-106474

## Scope

This chunk is a generated NBIO 6.1 shift/mask header slice for `DWC_E12MP_PHY_X4_NS_X4_2_RAWCMNX_DIG_MEM_*` registers. It contains C preprocessor `#define` constants and register-name comments only; there are no functions, structs, enums, conditionals, storage definitions, loops, or executable statements.

The range starts on the `_MASK` half of `DWC_E12MP_PHY_X4_NS_X4_2_RAWCMNX_DIG_MEM_CMN2_B2_R2`; that register's comment and `__DATA__SHIFT` are in the previous chunk. It then covers contiguous `DATA` field definitions through `CMN2_B2_R3` and onward across common-memory groups `CMN2`, `CMN3`, `CMN4`, and `CMN5`. The range ends on the `_MASK` half of `DWC_E12MP_PHY_X4_NS_X4_2_RAWCMNX_DIG_MEM_CMN5_B6_R20`; the following `CMN5_B6_R21` entry begins in the next chunk.

Within the requested range there are 1,829 visible `#define` lines and 914 visible register comments. The local pattern is highly regular:

- `DWC_E12MP_PHY_X4_NS_X4_2_RAWCMNX_DIG_MEM_CMN<n>_B<b>_R<r>__DATA__SHIFT` is always `0x0`.
- `DWC_E12MP_PHY_X4_NS_X4_2_RAWCMNX_DIG_MEM_CMN<n>_B<b>_R<r>__DATA_MASK` is always `0xFFFFL`.
- Each commented register name marks one 16-bit data word in a common-memory/bank/row style namespace.

## APIs And Data Defined

The public API surface is the macro namespace exported by this header. Consumers include the header and use these constants to encode or decode the `DATA` field of NBIO DWC E12MP PHY common-memory registers.

Visible register ranges include:

- Tail of `CMN2_B2`: `R2` mask only, then complete entries for `R3` through `R31`.
- Complete `CMN2_B3` through `CMN2_B7`: rows `R0` through `R31` for each bank.
- Complete `CMN3_B0` through `CMN3_B7`: rows `R0` through `R31` for each bank.
- Complete `CMN4_B0` through `CMN4_B7`: rows `R0` through `R31` for each bank.
- Complete `CMN5_B0` through `CMN5_B5`: rows `R0` through `R31` for each bank.
- Partial `CMN5_B6`: rows `R0` through `R20`, ending at the `R20` mask.

These macros define field layout only, not register addresses. The matching NBIO 6.1 address/default headers provide related symbols such as `smnDWC_E12MP_PHY_X4_NS_X4_2_RAWCMNX_DIG_MEM_CMN5_B6_R20_DEFAULT`; the chunk itself only states that each register exposes a low-16-bit `DATA` field.

## Control Flow

There is no direct runtime control flow in this chunk. Its behavior is compile-time substitution:

1. AMDGPU or power-management code includes `nbio_6_1_sh_mask.h` with the matching NBIO 6.1 address/default headers.
2. Driver code selects a DWC E12MP PHY common-memory register address from companion generated headers.
3. Register access helpers or raw bit operations use `__DATA__SHIFT` and `__DATA_MASK` to pack, preserve, or extract the 16-bit data payload.
4. Hardware-visible effects occur only when external code reads or writes the selected MMIO/SMN register.

Because every visible field starts at bit 0 and uses mask `0xFFFFL`, these constants describe a uniform 16-bit payload register family rather than complex multi-field packed registers.

## State And Invariants

- The chunk defines no mutable C state. It encodes hardware register layout as preprocessor integer literals.
- Every complete visible register entry has exactly one field, `DATA`, with shift `0x0` and mask `0xFFFFL`.
- The common-memory naming hierarchy appears to be `CMN` instance, bank `B`, and row/register `R`; those indices are part of the hardware ABI and should not be treated as interchangeable aliases.
- The constants imply that bits 15:0 contain meaningful data and upper bits are outside the `DATA` field. Consumers performing read-modify-write operations should not assume the upper bits are writable or irrelevant without hardware documentation.
- The repeated values are intentional generated data. Deduplicating them into one shared macro would change the exported token API that downstream code may reference by exact register name.
- The first and last entries are split by chunk boundaries, so local pair-validation over this chunk alone will report one orphan mask at the start and will not see the next row after the ending register.

## Dependencies

- `nbio_6_1_sh_mask.h` provides the surrounding include guard and the rest of the generated NBIO field namespace.
- Matching NBIO 6.1 address and default headers, especially `nbio_6_1_d.h` and `nbio_6_1_default.h`, are needed to bind these field layouts to actual register offsets and reset/default values.
- Direct in-tree include users found for this header include `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v6_1.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/mxgpu_ai.c`, and PowerPlay include wrappers under `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/`.
- Runtime use depends on AMDGPU/NBIO register access helpers and SMN/MMIO access paths outside this chunk.
- The true semantic meaning of each memory word, valid data values, reset behavior, and access permissions are not present in this sh/mask slice; they must come from generated register databases, default headers, hardware documentation, or established driver programming sequences.

## Risks

- Numeric fidelity is the main invariant. A changed shift or mask would compile cleanly but could cause the driver to read, write, or preserve the wrong bits in PHY common-memory registers.
- The section is generated and extremely repetitive, making manual review prone to boundary and copy/paste mistakes. Index tokens such as `CMN3_B7_R31` and `CMN4_B0_R0` differ only in small substrings.
- Consumers can combine a valid `DATA_MASK` macro with the wrong register address without compiler errors. The macro names and matching address-header symbols are the only local guardrails.
- The chunk does not indicate whether these memory rows are read-only, write-only, latch-on-read, require indirect access sequencing, or have side effects. Treating them as ordinary writable data words could be unsafe without the programming model.
- Upper 16 bits are not described by the `DATA` mask. Code that writes full 32-bit values should preserve or intentionally set upper bits according to external documentation.
- The chunk starts and ends mid-series. Automated completeness checks must include neighboring chunks to avoid false reports around `CMN2_B2_R2` and `CMN5_B6_R21`.

## Unresolved Cross-Chunk References

- Lines before 103732 contain the comment and shift for `DWC_E12MP_PHY_X4_NS_X4_2_RAWCMNX_DIG_MEM_CMN2_B2_R2` and earlier `CMN2_B2_R0`/`R1` entries.
- Lines after 106474 continue `CMN5_B6` starting at `R21` and likely complete the remaining rows/banks in the same generated memory table.
- Register address macros, base indices, and default values are outside this chunk, so this report cannot map any visible field to an actual SMN/MMIO address or reset value.
- Runtime users of the specific `DWC_E12MP_PHY_X4_NS_X4_2_RAWCMNX_DIG_MEM_*` macros are not visible in this chunk. Any access ordering, locking, indirect-index protocol, or PHY initialization sequence must be reconstructed from driver code and neighboring generated headers.
