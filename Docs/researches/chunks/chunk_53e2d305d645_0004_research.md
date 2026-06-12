# Chunk Research: chunk_53e2d305d645_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_8_0_sh_mask.h`
Line range: 7089-9436

## Scope

This chunk is a generated AMD MMHUB 1.8.0 register shift/mask header slice. It contains 2,185 visible `#define` lines plus register-family comments; there are no C functions, structs, enums, branches, loops, local variables, includes, or executable statements in the requested range.

The range starts in the middle of `DAGB4_RDCLI2`: the `VIRT_CHAN`, `CHECK_TLB_CREDIT`, and `URG_HIGH` shift definitions are immediately before line 7089, while this chunk begins with the remaining `DAGB4_RDCLI2` shifts and masks. The range ends in the middle of `MMEA0_GMI_WR_PRI_QUEUING`: only the first `GROUP0_QUEUING_COEFFICIENT__SHIFT` line is visible before the chunk boundary.

The visible API convention is:

- `REGISTER__FIELD__SHIFT` gives the least-significant bit position for a field.
- `REGISTER__FIELD_MASK` gives the packed bit mask for that field.
- Consumers combine these field constants with register offsets from `mmhub_1_8_0_offset.h`, typically through AMDGPU register helpers such as `REG_SET_FIELD`, `RREG32_SOC15`, and `WREG32_SOC15`.

## APIs And Data Defined

The public surface is compile-time macro metadata for MMHUB DAGB4 and MMEA0 register fields.

Major visible register groups:

- `DAGB4_RDCLI2` tail and complete `DAGB4_RDCLI3` through `DAGB4_RDCLI15`: read-client virtual-channel selection, TLB credit checking, urgency thresholds, max/min bandwidth control, OSD limiter enable, and max OSD fields.
- `DAGB4_RD_CNTL`, `DAGB4_RD_GMI_CNTL`, `DAGB4_RD_ADDR_DAGB`, read output/address DAGB burst and lazy-timer controls, read clock-gating controls, `DAGB4_RD_VC0_CNTL` through `DAGB4_RD_VC7_CNTL`, read credit pools, TLB credits, read-return credits, and read-client pending status registers.
- Complete `DAGB4_WRCLI0` through `DAGB4_WRCLI15`: write-client analogs of the read-client bandwidth, urgency, virtual-channel, TLB-credit, and OSD fields.
- `DAGB4_WR_CNTL`, `DAGB4_WR_GMI_CNTL`, `DAGB4_WR_ADDR_DAGB`, `DAGB4_WR_DATA_DAGB`, write output/address/data DAGB burst and lazy-timer controls, write clock-gating controls, `DAGB4_WR_VC0_CNTL` through `DAGB4_WR_VC7_CNTL`, write TLB/data/misc/OSD/atomic FIFO credits, snoop override bits, and write-client pending status registers.
- `DAGB4_DAGB_DLY`, `DAGB4_CNTL_MISC`, and `DAGB4_CNTL_MISC2`: DAGB delay, EA virtual-channel remapping, bandwidth-cycle settings, urgency boost/halt, clock-gating disables, busy-signal disables, swap control, HDP CID, and read-return deadlock credits.
- `DAGB4_FATAL_ERROR_*`, `DAGB4_FIFO_*`, `DAGB4_*_CREDITS_FULL`, `DAGB4_PERFCOUNTER_*`, and `DAGB4_L1TLB_REG_RW`: fatal-error filter/clear/status fields, FIFO and credit status bitmaps, performance-counter select/result controls, and L1 TLB register read/write controls.
- `MMEA0_DRAM_*`: DRAM client-to-group maps for CIDs 0-31 on read and write paths, group-to-VC maps, lazy request accumulation, CAM depth and reorder limits, page-burst limits, priority aging, queuing, fixed priority, urgency, and quantum priority registers.
- `MMEA0_GMI_*`: GMI client-to-group maps, group-to-VC maps, lazy request accumulation, CAM depth and reorder limits, page-burst limits, and priority aging. The final GMI queuing register begins but is not complete in this chunk.

Repeated field layouts are prominent:

- `DAGB4_*CLI<n>` registers use the same ten-field layout: `VIRT_CHAN`, `CHECK_TLB_CREDIT`, `URG_HIGH`, `URG_LOW`, `MAX_BW_ENABLE`, `MAX_BW`, `MIN_BW_ENABLE`, `MIN_BW`, `OSD_LIMITER_ENABLE`, and `MAX_OSD`.
- `DAGB4_*_DAGB_MAX_BURST*` and `DAGB4_*_DAGB_LAZY_TIMER*` pack eight 4-bit VC or client fields per 32-bit register.
- `MMEA0_*_CLI2GRP_MAP0/1` pack sixteen 2-bit client-group mappings per register, covering CIDs 0-15 in `MAP0` and CIDs 16-31 in `MAP1`.
- `MMEA0_*_GRP2VC_MAP`, `*_LAZY`, `*_CAM_CNTL`, `*_PAGE_BURST`, `*_PRI_AGE`, and `*_PRI_QUEUING` repeat nearly identical DRAM/GMI and read/write layouts.

## Control Flow

There is no runtime control flow in the chunk. The ordering is declarative and generated: each register comment is followed by one block of shift macros and one block of matching mask macros.

Typical consuming flow outside this header is:

1. MMHUB 1.8 driver code includes `mmhub/mmhub_1_8_0_offset.h` and `mmhub/mmhub_1_8_0_sh_mask.h`.
2. Code selects an offset such as `regDAGB4_RD_CNTL`, `regDAGB4_FATAL_ERROR_STATUS0`, `regMMEA0_DRAM_RD_CLI2GRP_MAP0`, or `regMMEA0_GMI_RD_LAZY`.
3. Callers encode or decode bitfields by shifting values with `REGISTER__FIELD__SHIFT` and masking with `REGISTER__FIELD_MASK`, often indirectly through `REG_SET_FIELD` or related AMDGPU helpers.
4. Hardware behavior changes in MMHUB request routing, bandwidth arbitration, clock-gating, credit accounting, error reporting, performance counting, or MMEA0 DRAM/GMI scheduling.

Because these are macros, an invalid pair of mask/shift constants generally compiles successfully and fails only as incorrect hardware programming or misleading diagnostics.

## State And Data Effects

The header itself has no mutable software state. It describes mutable MMHUB hardware register state controlled elsewhere.

Hardware state represented by this chunk includes:

- Read and write client routing into virtual channels, client urgency thresholds, TLB credit behavior, bandwidth limit enablement, min/max bandwidth values, OSD limiter enablement, and max OSD quotas.
- Read/write DAGB enablement, jump-ahead behavior, self-initialization disable bits, `WHOAMI` identities, jump mode, VC burst limits, lazy timers, and client-specific burst/lazy settings.
- Clock-gating and light-sleep timing for DAGB, L1TLB, and ATCVM read/write blocks, including `ON_DELAY`, `OFF_HYSTERESIS`, `LS_ASSERT_HYSTERESIS`, `LS_OVERRIDE`, and `SOFT_OVERRIDE`.
- Read/write VC credit sizing, TLB credits, read-return credits, write data/misc credits, OSD credits, atomic FIFO credits, and full/pending status bitmaps.
- Fatal-error capture and clearing state, including filter number, valid bit, CID, address low/high pieces, tag, VFID/VF, address space, IO/size/debug/fed bits, unit ID, op, security level, TMZ, snoop, invalidation, NACK, read-only, memory-log, and EOP flags.
- Performance counter state for counter low/high values, compare value, selector ranges, modes, enable/clear bits, triggers, clear-all, enable-any, and stop-on-saturate.
- MMEA0 DRAM and GMI grouping state: client-to-group maps, group-to-VC maps, request accumulation delays/timeouts, CAM depths, reorder limits, refill chaining, page-based chaining, page-burst thresholds, aging rates, queuing coefficients, fixed priority, urgency thresholds, and quantum priority weights.

Names containing `STATUS`, `PENDING`, `EMPTY`, `FULL`, `BUSY`, `COUNTER`, `VALID`, or `CREDITS_FULL` are status/readback-oriented by convention. Names containing `CNTL`, `ENABLE`, `DISABLE`, `CLEAR`, `OVERRIDE`, `CREDIT`, `MAP`, `LAZY`, `CAM_CNTL`, `PRI`, `BURST`, `REMAPPING`, or `REG_RW` are programming/control-oriented by convention. Access permissions, reset defaults, write-one-to-clear rules, and legal value ranges are not encoded in this shift/mask header.

## Dependencies

- The matching register address definitions are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_8_0_offset.h`; this chunk supplies only field positions and masks.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v1_8.c` directly includes both `mmhub_1_8_0_offset.h` and `mmhub_1_8_0_sh_mask.h`. That driver file programs MMHUB VM aperture, page-table, TLB, cache, protection-fault, clock-gating, and power-gating state through SOC15 register helpers.
- `mmhub_v1_8.c` depends heavily on field macros from the same header set, but the specific `DAGB4_*` and `MMEA0_*` definitions in this chunk are mostly register database surface rather than obvious direct call-site constants in the sampled driver file.
- The offset header confirms corresponding offsets for this chunk's registers, including `regDAGB4_RDCLI2` through `regDAGB4_L1TLB_REG_RW`, `regMMEA0_DRAM_*`, and `regMMEA0_GMI_*`.
- Similar register-family names occur in neighboring generations such as `mmhub_1_7_sh_mask.h`, `mmhub_2_0_0_sh_mask.h`, and `mmhub_2_3_0_sh_mask.h`; the names and layouts are useful for comparison but must not be mixed with MMHUB 1.8 offsets unless a driver explicitly handles that ASIC generation.
- The authoritative semantics likely come from AMD's generated ASIC register database and hardware documentation. This generated header preserves token names, masks, and shifts but does not explain policy meaning or reset behavior.

## Risks And Invariants

- Numeric fidelity is the central invariant. A one-bit shift or mask error can silently route traffic through the wrong VC, alter credit accounting, hide an error status bit, or program an unintended priority field.
- The chunk starts and ends on partial register definitions. A completeness checker must merge with the previous chunk for all of `DAGB4_RDCLI2` and with the next chunk for all of `MMEA0_GMI_WR_PRI_QUEUING`.
- `DAGB4_RDCLI*` and `DAGB4_WRCLI*` are structurally repetitive and differ mainly by client index and read/write prefix, making generated or manual review vulnerable to off-by-one and prefix-copy errors.
- `MMEA0_*_CLI2GRP_MAP*` fields are dense 2-bit client mappings. Swapping `CID` indexes, DRAM versus GMI prefixes, read versus write prefixes, or `MAP0` versus `MAP1` would still compile while changing hardware request grouping.
- Credit and OSD fields affect flow control. Too-small values can throttle or deadlock traffic; too-large values can overcommit downstream structures. The header does not expose safe programming bounds beyond bit width.
- Clock-gating `SOFT_OVERRIDE`, light-sleep override, and disable-CG bits can affect power management and idle behavior. Misuse may create hangs, excess power, or misleading busy status.
- Fatal-error status fields are split across four registers; address, CID, tag, VFID, operation, security, snoop, and NACK interpretation requires coordinated reads outside this chunk.
- Full-width masks such as `0xFFFFFFFFL` for pending/busy and performance-counter low fields are intentional 32-bit fields, not missing subfield masks.
- Generated spellings are API. Names such as `DAGB`, `ATCVM`, `UTCL2_CID`, `RDRET`, `DBGMSK`, `WRTMZ`, `RDTMZ`, `PRI_QUANT_PRI*`, and `MMEA0` should not be normalized by tooling.

## Unresolved Cross-Chunk References

- `DAGB4_RDCLI2__VIRT_CHAN__SHIFT`, `DAGB4_RDCLI2__CHECK_TLB_CREDIT__SHIFT`, and `DAGB4_RDCLI2__URG_HIGH__SHIFT` are immediately before line 7089, so this chunk only contains the tail of that register's shift list plus its masks.
- Earlier chunks define `DAGB4_RDCLI0`, `DAGB4_RDCLI1`, and the start of `DAGB4_RDCLI2`, as well as the header guard and earlier MMHUB register families.
- `MMEA0_GMI_WR_PRI_QUEUING` begins at the end of the chunk and continues after line 9436; the visible range only includes `GROUP0_QUEUING_COEFFICIENT__SHIFT`.
- The offset header includes additional `MMEA0_GMI_*` priority registers after the visible range, including fixed-priority, urgency, urgency masking, and quantum-priority registers that are not covered here.
- Legal values, reset defaults, privilege/VMID implications, write-one-to-clear behavior, and any sequencing requirements for DAGB or MMEA0 programming are outside this generated `*_sh_mask.h` slice.
