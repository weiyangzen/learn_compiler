# Chunk Research: chunk_610903ded7b6_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_2_3_0_sh_mask.h`
Line range: 9719-10331

## Scope

This chunk is the final slice of the generated AMD MMHUB 2.3.0 shift/mask header. It contains C preprocessor constants for MMHUB register bitfields and closes the `_mmhub_2_3_0_SH_MASK_HEADER` include guard.

The range starts in the middle of `MMVM_INVALIDATE_ENG6_REQ`: lines 9719-9722 contain only the last four mask definitions for that request register. The matching `ENG6_REQ` comment and its shift definitions are immediately before this chunk. After that split start, the chunk defines complete field layouts for `MMVM_INVALIDATE_ENG6_ACK` through the remaining ENG6 address/reserve registers, complete TLB invalidation engine layouts for ENG7 through ENG17, and MML2TLB status/performance-counter field layouts. It ends with `#endif`.

There are no functions, structs, enums, typedefs, inline helpers, or executable statements in this line range. The public surface is 500 `#define` macros plus address-block and register-name comments.

## APIs And Data Defined

The macro API is a set of generated names shaped as:

- `<REGISTER>__<FIELD>__SHIFT` for bit positions.
- `<REGISTER>__<FIELD>_MASK` for bit masks.

Visible invalidation-engine register families:

- `MMVM_INVALIDATE_ENG6_REQ` tail masks only: `INVALIDATE_L1_PTES`, `CLEAR_PROTECTION_FAULT_STATUS_ADDR`, `LOG_REQUEST`, and `INVALIDATE_4K_PAGES_ONLY`.
- `MMVM_INVALIDATE_ENG6_ACK`, `ADDR_RANGE_LO32`, `ADDR_RANGE_HI32`, and `RESERVE0` through `RESERVE2`.
- Full repeated groups for `MMVM_INVALIDATE_ENG7` through `MMVM_INVALIDATE_ENG17`: `SEM`, `REQ`, `ACK`, `ADDR_RANGE_LO32`, `ADDR_RANGE_HI32`, and `RESERVE0` through `RESERVE2`.

The invalidation-engine bit layout is regular across ENG7-ENG17 and matches the complete ENG6 pieces visible across the chunk boundary:

- `SEM.SEMAPHORE`: bit 0, mask `0x00000001`.
- `REQ.PER_VMID_INVALIDATE_REQ`: bits 0-15, mask `0x0000FFFF`.
- `REQ.FLUSH_TYPE`: bits 16-18, mask `0x00070000`.
- `REQ.INVALIDATE_L2_PTES`: bit 19, mask `0x00080000`.
- `REQ.INVALIDATE_L2_PDE0`, `PDE1`, and `PDE2`: bits 20-22, masks `0x00100000`, `0x00200000`, and `0x00400000`.
- `REQ.INVALIDATE_L1_PTES`: bit 23, mask `0x00800000`.
- `REQ.CLEAR_PROTECTION_FAULT_STATUS_ADDR`: bit 24, mask `0x01000000`.
- `REQ.LOG_REQUEST`: bit 25, mask `0x02000000`.
- `REQ.INVALIDATE_4K_PAGES_ONLY`: bit 26, mask `0x04000000`.
- `ACK.PER_VMID_INVALIDATE_ACK`: bits 0-15, mask `0x0000FFFF`.
- `ACK.SEMAPHORE`: bit 16, mask `0x00010000`.
- `ADDR_RANGE_LO32.S_BIT`: bit 0, mask `0x00000001`.
- `ADDR_RANGE_LO32.LOGI_PAGE_ADDR_RANGE_LO31`: bits 1-31, mask `0xFFFFFFFE`.
- `ADDR_RANGE_HI32.LOGI_PAGE_ADDR_RANGE_HI5`: bits 0-4, mask `0x0000001F`.
- `RESERVE0`, `RESERVE1`, and `RESERVE2` expose `DUMMY` as a full 32-bit field, mask `0xFFFFFFFF`.

Visible MML2TLB blocks:

- `addressBlock: mmhub_mmutcl2_mml2tlbpfdec`
  - `MML2TLB_TLB0_STATUS.BUSY`: bit 0, mask `0x00000001`.
  - `MML2TLB_TLB0_STATUS.FOUND_PARITY_ERRORS`: bit 1, mask `0x00000002`.
- `addressBlock: mmhub_mmutcl2_mml2tlbpldec`
  - `MML2TLB_PERFCOUNTER0_CFG` through `MML2TLB_PERFCOUNTER3_CFG` share `PERF_SEL` bits 0-7, `PERF_SEL_END` bits 8-15, `PERF_MODE` bits 24-27, `ENABLE` bit 28, and `CLEAR` bit 29.
  - `MML2TLB_PERFCOUNTER_RSLT_CNTL` defines counter selection bits 0-3, start trigger bits 8-15, stop trigger bits 16-23, `ENABLE_ANY` bit 24, `CLEAR_ALL` bit 25, and `STOP_ALL_ON_SATURATE` bit 26.
- `addressBlock: mmhub_mmutcl2_mml2tlbprdec`
  - `MML2TLB_PERFCOUNTER_LO.COUNTER_LO`: full 32-bit low counter word.
  - `MML2TLB_PERFCOUNTER_HI.COUNTER_HI`: bits 0-15.
  - `MML2TLB_PERFCOUNTER_HI.COMPARE_VALUE`: bits 16-31.

## Control Flow

This chunk has no runtime control flow. Its macros are compile-time bitfield metadata consumed by driver code through helper macros such as `REG_SET_FIELD` and `REG_GET_FIELD`.

The relevant MMHUB 2.3 invalidation flow is outside this header:

1. `mmhub_v2_3_get_invalidate_req()` in `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v2_3.c` builds a request value with `REG_SET_FIELD(req, MMVM_INVALIDATE_ENG0_REQ, ...)`.
2. `mmhub_v2_3_init()` stores the ENG0 semaphore/request/ack register offsets in `struct amdgpu_vmhub` and computes `hub->eng_distance` from ENG1 minus ENG0 request offsets.
3. Runtime invalidation users can address other engines by adding that computed distance rather than naming every ENGn field macro.
4. `mmhub_v2_3_program_invalidation()` loops over 18 engines and writes `0xffffffff` / `0x1f` to the address-range registers using `hub->eng_addr_distance`.

Because the field layout is identical across the engines visible here, the driver can use ENG0 field names to construct request words that are valid for ENG6-ENG17 as well. This chunk therefore participates in control flow indirectly by preserving the ASIC contract for those generated fields.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes.

Consumers use these constants to affect hardware state:

- Invalidation-engine semaphores and acknowledgements coordinate MMHUB TLB invalidation completion.
- Per-VMID request bits select which VMIDs are invalidated.
- Request flags select L2 PTE/PDE and L1 PTE invalidation behavior, optional protection-fault-address clearing, optional logging, and optional 4 KiB-only invalidation.
- Address-range fields bound range-based invalidation. In MMHUB 2.3 setup, all 18 engines are programmed to cover the full visible range by writing the LO field to all ones and HI field to `0x1f`.
- MML2TLB status bits expose busy and parity-error state.
- MML2TLB performance-counter config/result macros select events, trigger windows, enable/clear counters, stop on saturation, and read low/high counter words.

The paired generated offset header places `mmMMVM_INVALIDATE_ENG6_SEM` at offset `0x0a30` and `mmMMVM_INVALIDATE_ENG17_ADDR_RANGE_HI32` at `0x0a8c`, all with base index 1. It places `mmMML2TLB_TLB0_STATUS` at `0x0aa5`, perf counter config registers at `0x0ac0`-`0x0ac4`, and perf counter result registers at `0x0ac8`-`0x0ac9`. The paired default header gives `MMVM_INVALIDATE_ENG6_REQ` through `ENG17_REQ` default value `0x02f80000`; most visible semaphore, ack, range, reserve, status, and counter registers default to zero, except `mmMML2TLB_PERFCOUNTER_RSLT_CNTL_DEFAULT` at `0x04000000`.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v2_3.c` includes both `mmhub/mmhub_2_3_0_offset.h` and this `mmhub/mmhub_2_3_0_sh_mask.h`.
- Field insertion/extraction depends on AMD register helper macros such as `REG_SET_FIELD` and `REG_GET_FIELD`; this header supplies the token-pasted `__SHIFT` and `_MASK` names those helpers require.
- Register address construction depends on `mmhub_2_3_0_offset.h`; this chunk only defines bit positions and masks, not MMIO offsets.
- Reset-value reasoning depends on `mmhub_2_3_0_default.h`; this chunk does not define hardware defaults.
- MMIO access depends on AMDGPU/SOC15 helpers such as `SOC15_REG_OFFSET`, `WREG32_SOC15_OFFSET`, and `RREG32_SOC15` in code outside this header.
- The generated MMHUB 2.3.0 register database is the implicit upstream source of truth; this header should be treated as generated hardware ABI data.

## Risks And Invariants

- Numeric bit positions and masks must remain exact. A one-bit shift error can invalidate the wrong VMID set, omit required L1/L2 invalidation, or poll the wrong acknowledgement bit.
- ENG7-ENG17 must remain layout-compatible with ENG0 and ENG1 because the MMHUB 2.3 driver constructs invalidate request values with ENG0 field names while register selection is handled by engine spacing.
- The line range starts mid-register. Any chunk-local parser that expects every visible mask to have a visible shift in the same chunk will falsely flag the ENG6 request tail.
- `ADDR_RANGE_HI32` exposes only `LOGI_PAGE_ADDR_RANGE_HI5` in this MMHUB version. Other MMHUB generations can use wider high-address fields, so cross-generation refactors must not blindly copy this mask.
- `RESERVE*__DUMMY_MASK 0xFFFFFFFF` names reserved registers as full-width dummy fields. Consumers should not infer ordinary writable semantics without hardware documentation.
- `MML2TLB_PERFCOUNTER_HI` combines a 16-bit counter high field and a 16-bit compare value in the same register. Read/modify/write code must preserve the half it is not targeting.
- The closing `#endif` belongs to the include guard opened near the top of the file, outside this chunk. The chunk is not a standalone compilable header slice.
- Macro names are part of the API. Token-pasting users require exact register and field spellings, including double underscores and suffixes.

## Unresolved Cross-Chunk References

- Lines before 9719 contain the opening include guard, address blocks, earlier MMHUB fields, ENG0-ENG5 definitions, `MMVM_INVALIDATE_ENG6_SEM`, and the first part of `MMVM_INVALIDATE_ENG6_REQ`.
- The offset/default pairing for this chunk lives in separate generated files: `mmhub_2_3_0_offset.h` and `mmhub_2_3_0_default.h`.
- Runtime invalidation locking, request submission, ack polling, and timeout behavior are in common AMDGPU VM hub code and `mmhub_v2_3.c`, not in this generated header.
- Actual meanings of `FLUSH_TYPE`, `LOG_REQUEST`, `INVALIDATE_4K_PAGES_ONLY`, perf event selector values, and trigger encodings are not enumerated in this chunk.
- Whether MML2TLB performance-counter registers are exposed through debugfs, tests, or diagnostics is not visible from this chunk alone.
