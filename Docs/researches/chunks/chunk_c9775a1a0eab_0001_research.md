# Chunk Research: chunk_c9775a1a0eab_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_3_0_2_sh_mask.h`
Line range: 1-2378

## Scope

This chunk is the opening slice of the generated MMHUB 3.0.2 shift/mask header. It starts with the AMD MIT-style license, opens the `_mmhub_3_0_2_SH_MASK_HEADER` include guard, and defines field-position macros for the `mmhub_dagbdec` address block.

The range is data-only C preprocessor content. It contains no functions, structs, enums, inline helpers, or executable statements. The visible register fields cover the complete `DAGB0` read-client group, the complete `DAGB0` write-client group, DAGB0 shared status/performance/SDP/error-control blocks, and then stops inside `DAGB0_FATAL_ERROR_STATUS4`. The chunk does not close the include guard and is not a standalone complete header.

## APIs And Data Defined

- The public API surface is a generated set of `#define` constants named like `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- `__SHIFT` constants define the bit offset for a field inside a 32-bit register value.
- `_MASK` constants define the field bitmask, usually with an `L` suffix and frequently spanning full 32-bit words for bitmap-style registers.
- In this requested range there are 2,175 visible `#define` lines: 1,088 `__SHIFT` definitions, 1,086 `_MASK` definitions, and the include-guard macro. The shift/mask count differs because the line range ends before all masks for `DAGB0_FATAL_ERROR_STATUS4` are visible.

Major visible register families include:

- `DAGB0_RDCLI0` through `DAGB0_RDCLI23`: per-read-client virtual channel, TLB credit checking, urgency thresholds, max/min bandwidth limiters, OSD limiter enable, and max OSD fields. These 24 clients share the same field layout.
- `DAGB0_RD_CNTL`, `DAGB0_RD_IO_CNTL`, and `DAGB0_RD_GMI_CNTL`: read-side bandwidth windowing, VC round-robin, shared VC count, and priority override fields for IO/GMI clients.
- `DAGB0_RD_ADDR_DAGB`, read clock-gating controls, max-burst/lazy-timer tables for clients 0-23, VC credit controls, TLB credits, read-return credits, pending-status bitmaps, and no-allocate override bitmaps.
- `DAGB0_WRCLI0` through `DAGB0_WRCLI23`: per-write-client fields mirroring the read-client layout.
- `DAGB0_WR_CNTL`, `DAGB0_WR_IO_CNTL`, and `DAGB0_WR_GMI_CNTL`: write-side bandwidth windowing, VC round-robin, update control, and priority override fields.
- `DAGB0_WR_ADDR_DAGB` and `DAGB0_WR_DATA_DAGB`: separate write address/data DAGB controls, max-burst tables, and lazy-timer tables for clients 0-23.
- `DAGB0_WR_VC0_CNTL` through `DAGB0_WR_VC5_CNTL`, IO/GMI VC controls, write TLB credits, write data/misc credits, data FIFO credit controls, atomic FIFO credit controls, pending-status bitmaps, GPU snoop override, and no-allocate override fields.
- DAGB0 common/debug blocks: delay injection, misc control, busy overrides, parity controls, FIFO empty/full bitmaps, read/write credit-full bitmaps, performance counters, L1TLB register read/write controls, and reserved registers.
- `DAGB0_SDP_*`: SDP read bandwidth control, priority overrides, read/write VC priority maps, client-to-SDP VC maps, enable bit, credit/tag/VCC/VCD reserve fields, error status, request-control overrides, always-on/misc settings, and arbitration controls.
- `DAGB0_FATAL_ERROR_*`: fatal error filter, clear, and status fields for validity, client ID, address fragments, tags, VF metadata, operation metadata, snoop/invalidate/NACK flags, and the beginning of priority/chain/full/drop/no-allocate status.

## Control Flow

There is no runtime control flow in this chunk. The macros are compile-time constants used by AMDGPU register-access helpers.

The typical consuming flow is:

1. `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v3_0_2.c` includes `mmhub_3_0_2_offset.h` and this `mmhub_3_0_2_sh_mask.h` file.
2. Driver code references register names through helper macros such as `REG_SET_FIELD` and `REG_GET_FIELD`.
3. Those helpers token-paste a register and field name into the generated `__SHIFT` and `_MASK` macro names from this header.
4. The resulting bit operations build or decode values that are passed to MMIO helpers such as `RREG32_SOC15`, `WREG32_SOC15`, and offset variants.

This chunk therefore affects driver behavior indirectly. Incorrect masks or shifts would cause later MMHUB programming and status decoding to touch the wrong bits while still compiling successfully.

## State And Data Effects

- The chunk has no mutable state and performs no reads or writes.
- Its constants describe bit layout for hardware MMIO registers in MMHUB DAGB0.
- Consumer state affected through these definitions includes read/write client virtual-channel assignment, bandwidth throttling, OSD limits, TLB and FIFO credits, pending/busy state reporting, GPU snoop/no-allocate override controls, SDP request behavior, clock-gating controls, performance counters, parity/error handling, and fatal error reporting.
- Full-width bitmap masks such as pending-status and override fields represent per-client or per-lane state in one 32-bit register.
- Repeated client and VC blocks are part of the generated hardware ABI. Their order and naming are not executable, but token-pasting consumers require exact macro names.

## Dependencies

- Direct in-tree consumer found in this repository: `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v3_0_2.c` includes this header.
- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_3_0_2_offset.h`; it supplies register offsets while this file supplies field positions and masks.
- AMDGPU register helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, `RREG32_SOC15`, `WREG32_SOC15`, and `WREG32_SOC15_OFFSET` depend on the generated naming contract.
- `navi10_enum.h` and other ASIC enum/header files provide related field values, client IDs, and enum constants consumed by the same MMHUB implementation.
- Neighbor generated headers such as `mmhub_3_0_1_sh_mask.h`, `mmhub_3_3_0_sh_mask.h`, and older MMHUB headers contain similar DAGB definitions; they are useful for comparison but are separate ASIC contracts.

## Risks And Invariants

- The main invariant is exact generated-register-map fidelity. A one-bit shift or mask error can silently corrupt MMHUB setup, fault decoding, or diagnostic state.
- Shift and mask macros must remain paired by register and field. The requested range ends mid-register, so local pair-count validation must allow a cross-chunk continuation for `DAGB0_FATAL_ERROR_STATUS4`.
- Repeated client blocks must preserve their client indices. Copying a `DAGB0_RDCLI*` or `DAGB0_WRCLI*` field set to the wrong client number would compile but program the wrong client policy.
- Read and write blocks intentionally share many layouts but are not identical. Write-side definitions add data DAGB, data/atomic FIFO credits, GPU snoop override, and DBUS pending status that do not exist on the read side.
- Some masks are full-width bitmaps, not scalar fields. Treating every mask as a single-field width for validation or documentation would misinterpret pending and override registers.
- The header uses generated macro names as an API. Renames, suffix changes, or style-only normalization can break token-pasting helper macros.
- This chunk opens the include guard but does not close it. Syntax and preprocessor completeness can only be validated against the full file.

## Unresolved Cross-Chunk References

- `DAGB0_FATAL_ERROR_STATUS4` continues after line 2378 with the missing `WADDR_PHASE` and `NOALLOC` masks.
- The next register block, `DAGB0_SDP_CGTT_CLK_CTRL`, starts after this chunk and is not covered here.
- Later chunks contain the rest of the full header, including additional address blocks such as `DAGB1` and the closing `#endif`.
- Numeric register offsets are outside this file and must be reconciled with `mmhub_3_0_2_offset.h`.
- Runtime usage paths beyond the direct include in `mmhub_v3_0_2.c` depend on helper macro expansion and may not reference these generated names as plain text.
- The generator or source database for MMHUB 3.0.2 register definitions is not visible in this chunk, so the authoritative reason for field layout differences across ASIC versions remains external.
