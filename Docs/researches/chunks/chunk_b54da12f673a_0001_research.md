# Chunk Research: chunk_b54da12f673a_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_3_0_1_sh_mask.h`
Line range: 1-2367

## Scope

This chunk is the opening slice of the generated AMD MMHUB 3.0.1 shift/mask header. It contains the AMD MIT-style license, opens the `_mmhub_3_0_1_SH_MASK_HEADER` include guard, and starts the `mmhub_dagbdec` address block.

The range is data-only C preprocessor content. It contains no functions, structs, enums, inline helpers, or executable statements. Its public surface is a generated set of bit-field `__SHIFT` and `_MASK` macros for DAGB0 decode, arbitration, credit, pending, clock-control, performance-counter, L1TLB, reserve, and SDP bandwidth/priority registers. The chunk ends mid-register at `DAGB0_SDP_PRIORITY_OVERRIDE`: only the first three shift macros for that register are visible in this range, while the rest of its shifts and all masks are in the next source chunk.

## APIs And Data Defined

- The visible API consists of 2,178 `#define` directives: one include-guard macro, 1,090 field shift macros, and 1,087 field mask macros.
- Macro names follow the generated AMD register-field pattern `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. Consumers combine these with the matching `regREGISTER` offset macros from `mmhub_3_0_1_offset.h`.
- The range defines 163 visible register comment blocks under `mmhub_dagbdec`.
- `DAGB0_RDCLI0` through `DAGB0_RDCLI29` define identical read-client field layouts: virtual channel, TLB-credit checking, high/low urgency thresholds, max/min bandwidth controls, OSD limiter enable, and maximum outstanding depth.
- Read-side global controls include `DAGB0_RD_CNTL`, `DAGB0_RD_IO_CNTL`, `DAGB0_RD_GMI_CNTL`, `DAGB0_RD_ADDR_DAGB`, read clock-gating controls, L1TLB read clock controls, four read address max-burst/lazy-timer pairs, read VC controls `DAGB0_RD_VC0_CNTL` through `DAGB0_RD_VC5_CNTL`, IO/GMI VC controls, read miscellaneous control, read TLB credits, and read-client pending-status registers.
- `DAGB0_WRCLI0` through `DAGB0_WRCLI29` mirror the per-client write configuration shape visible on read clients: virtual channel, TLB-credit checking, urgency thresholds, bandwidth controls, OSD limiter controls, and maximum outstanding depth.
- Write-side global controls include `DAGB0_WR_CNTL`, `DAGB0_WR_IO_CNTL`, `DAGB0_WR_GMI_CNTL`, `DAGB0_WR_ADDR_DAGB`, write clock-gating controls, L1TLB write clock controls, four write address max-burst/lazy-timer pairs, write data DAGB controls and data max-burst/lazy-timer pairs, write VC controls `DAGB0_WR_VC0_CNTL` through `DAGB0_WR_VC5_CNTL`, IO/GMI VC controls, write TLB/data/misc/fifo/atomic credits, write pending-status registers, and write-client GPU snoop override registers.
- End-of-range blocks cover DAGB delay and miscellaneous controls, FIFO/credit fullness status, three DAGB performance counter configuration registers plus result control, L1TLB register read/write control, reserve registers, `DAGB0_SDP_RD_BW_CNTL`, and the beginning of `DAGB0_SDP_PRIORITY_OVERRIDE`.

## Control Flow

There is no runtime control flow in this header slice. It affects execution indirectly through macro expansion in MMHUB driver code.

The typical consuming flow is:

1. MMHUB 3.0.1 code includes `mmhub_3_0_1_offset.h` and this matching `mmhub_3_0_1_sh_mask.h`.
2. Driver code reads or writes a register using SOC15 MMIO helpers such as `RREG32_SOC15`, `WREG32_SOC15`, or offset variants.
3. `REG_SET_FIELD` and `REG_GET_FIELD` style helpers paste the register and field names to locate the `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` macros from this file.
4. The resulting constants are used to pack field values into 32-bit register words or extract field values from hardware state.

Incorrect definitions here can alter control flow in consumers by changing which bits are set, cleared, or decoded during MMHUB initialization, VM/GART programming, fault handling, clock-gating, performance monitoring, client arbitration, and status polling.

## State And Data Effects

- This chunk has no mutable C state and performs no hardware access by itself.
- The macros describe hardware register bit layout for DAGB0 MMHUB state. They are compile-time data used by runtime MMIO paths.
- Visible fields influence or report client virtual-channel selection, read/write arbitration urgency, bandwidth throttling, OSD limiting, TLB-credit behavior, IO/GMI routing controls, read/write address and data burst scheduling, lazy timers, VC credit pools, FIFO fullness/emptiness, pending client work, GPU snoop override enable/value bits, clock-gating controls, parity/check behavior, performance counter selection/control, L1TLB register access, and SDP bandwidth/priority behavior.
- Many status registers expose full-word bitmaps, for example `*_PENDING__BUSY_MASK`, `DAGB0_FIFO_EMPTY__EMPTY_MASK`, `DAGB0_FIFO_FULL__FULL_MASK`, and credit-full masks. Consumers must interpret those bitmaps using the associated hardware client topology rather than treating them as scalar fields.
- The visible `DAGB0_RESERVE1` through `DAGB0_RESERVE4` macros reserve full 32-bit fields. They are still part of the generated ABI and may be used for raw register preservation or compatibility even if not semantically meaningful in current open driver code.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v3_0_1.c` directly includes this header with `mmhub/mmhub_3_0_1_offset.h`. It uses generated masks and shifts through `REG_SET_FIELD` and `REG_GET_FIELD` for MMHUB fault status, invalidation requests, TLB setup, L2 cache setup, VM context programming, system aperture programming, clock-gating, and framebuffer location reads.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_3_0_1_offset.h` is the matching offset/base-index header. For the DAGB0 registers in this chunk it provides `regDAGB0_*` offsets and base indices; this file provides only field shifts and masks.
- The SOC15 register access layer and AMDGPU helper macros provide the token-pasting contract expected by this header: register names are passed without the `reg` prefix to field helpers and with the `reg` prefix to MMIO address helpers.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/gmc_v11_0.c` selects `mmhub_v3_0_1_funcs` for relevant ASICs, making this generated register contract part of the GMC/MMHUB initialization path.
- Neighbor headers such as `mmhub_3_0_1_default.h`, later chunks of `mmhub_3_0_1_sh_mask.h`, and nearby MMHUB versions are comparison points, but the visible driver dependency is specifically the 3.0.1 offset/mask pairing.

## Risks And Invariants

- Numeric fidelity is the core invariant. A single incorrect shift or mask can silently pack a value into the wrong hardware field or decode the wrong status bit while still compiling cleanly.
- Shift and mask macros must remain paired for each complete field. This chunk has two fewer mask macros than shift macros because it opens the include guard and ends after three `DAGB0_SDP_PRIORITY_OVERRIDE` shift definitions before that register's masks appear.
- Repeated client blocks are intentionally duplicated. `DAGB0_RDCLI*` and `DAGB0_WRCLI*` instances have matching layouts, but instance numbers identify distinct hardware clients and must not be collapsed unless every token-pasting consumer is updated.
- Full-word masks such as `0xFFFFFFFFL` are intentional for bitmap/status/override registers. Treating them as suspicious overflow or signed constants would be wrong in this generated 32-bit register context.
- Credit and VC fields have narrow masks packed into shared registers. Width or offset mistakes can produce invalid arbitration and back-pressure behavior, with symptoms that may look like hangs, timeouts, or performance regressions rather than immediate faults.
- Clock-gating and parity-related fields in `DAGB0_*_CGTT_CLK_CTRL` and `DAGB0_CNTL_MISC2` affect low-level power and reliability behavior. Incorrect bit definitions can cause hard-to-debug idle, reset, or RAS behavior.
- The include guard opens in this chunk and closes later in the full file, so lines 1-2367 are not a standalone complete header.
- Manual edits are high risk because this is generated hardware metadata. Changes should normally come from the authoritative register database or from a documented hardware erratum.

## Unresolved Cross-Chunk References

- The rest of `DAGB0_SDP_PRIORITY_OVERRIDE` begins immediately after line 2367. The visible fields `OVERRIDE0_PRIORITY`, `OVERRIDE0_CLIENT_ID`, and `OVERRIDE0_ENABLE_DRAM_RD` do not have their masks in this chunk.
- Later chunks contain additional SDP registers after `DAGB0_SDP_PRIORITY_OVERRIDE`, the remainder of MMHUB 3.0.1 field definitions outside DAGB0, and the closing include guard.
- Field defaults are not in this chunk; defaults, where generated, require the matching default header.
- Register offsets and base indices are not in this chunk; absolute MMIO addresses require `mmhub_3_0_1_offset.h` and SOC15 base-address machinery.
- Runtime semantics for fields such as client IDs, VC mapping, pending bitmap positions, performance counter events, and SDP override behavior require the consuming AMDGPU code or the hardware register database. This chunk exposes names and bit positions, not a complete behavioral specification.
