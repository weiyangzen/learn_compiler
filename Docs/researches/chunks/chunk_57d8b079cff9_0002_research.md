# Chunk Research: chunk_57d8b079cff9_0002

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_7_sh_mask.h`
Line range: 2366-4719

## Scope

This chunk is part of a generated AMDGPU MMHUB ASIC register shift/mask header. It contains only C preprocessor constants: `#define` symbols for register field bit shifts and masks. There are no functions, structs, enums, storage definitions, inline helpers, or executable statements in this range.

The covered range starts in the middle of the `DAGB1_RD_VC1_CNTL` register field definitions and ends in the middle of `DAGB2_WR_OUTPUT_DAGB_MAX_BURST`. Within the range, the file transitions from the end of the `mmhub_dagb_dagbdec1` address block to the start of `mmhub_dagb_dagbdec2`.

## API Surface

The "APIs" exposed by this chunk are macro names consumed by AMDGPU register programming code. Each register field has a pair of macros:

- `<REGISTER>__<FIELD>__SHIFT`: bit offset for a field.
- `<REGISTER>__<FIELD>_MASK`: field mask, usually with an `L` suffix.

The chunk contains approximately 2,187 macro definitions: 1,091 shift macros and 1,096 mask macros. These are compile-time constants intended to be combined with the matching register offset definitions from the companion address header, normally `mmhub_1_7_offset.h` or adjacent generated headers.

Important register families exposed in this chunk:

- `DAGB1_RD_VC1_CNTL` tail and full `DAGB1_RD_VC2_CNTL` through `DAGB1_RD_VC7_CNTL`: read virtual-channel credit, bandwidth, and outstanding-request limits.
- `DAGB1_RD_CNTL_MISC`, `DAGB1_RD_TLB_CREDIT`, `DAGB1_RD_RDRET_CREDIT_CNTL`, `DAGB1_RD_RDRET_CREDIT_CNTL2`: read-side pooled credits, TLB credits, and read-return credit partitioning.
- `DAGB1_RDCLI_*_PENDING`: read-client pending bitmaps for ASK, GO, global-send, TLB, OARB, and OSD stages.
- `DAGB1_WRCLI0` through `DAGB1_WRCLI15`: write-client virtual channel, TLB-credit checking, urgency thresholds, bandwidth windows, and OSD limiter fields.
- `DAGB1_WR_CNTL`, `DAGB1_WR_GMI_CNTL`, `DAGB1_WR_ADDR_DAGB`, `DAGB1_WR_DATA_DAGB`: write-side global DAGB control, GMI control, address/data DAGB enablement, jump-ahead, self-init, and `WHOAMI` fields.
- `DAGB1_WR_OUTPUT_DAGB_*`, `DAGB1_WR_ADDR_DAGB_*`, `DAGB1_WR_DATA_DAGB_*`: per-VC and per-client max-burst and lazy-timer nibble fields.
- `DAGB1_WR_CGTT_CLK_CTRL`, `DAGB1_L1TLB_WR_CGTT_CLK_CTRL`, `DAGB1_ATCVM_WR_CGTT_CLK_CTRL`: write-side clock gating/timing/override controls.
- `DAGB1_WR_VC0_CNTL` through `DAGB1_WR_VC7_CNTL`: write virtual-channel credit and bandwidth limiter fields.
- `DAGB1_WR_*_CREDIT*`: data, misc, OSD, TLB, and atomic FIFO credit controls.
- `DAGB1_WRCLI_GPU_SNOOP_OVERRIDE*` and `DAGB1_WRCLI_*_PENDING`: write-client snoop override and pending state bitmaps.
- `DAGB1_CNTL_MISC`, `DAGB1_CNTL_MISC2`: shared DAGB1 VC remapping, bandwidth timing, clock gating disables, busy masking, HDP CID, and RDRET FIFO deadlock credits.
- `DAGB1_FATAL_ERROR_*`: fatal error filter, clear, and status decoding fields.
- `DAGB1_FIFO_*`, `DAGB1_*_CREDITS_FULL`: FIFO empty/full and credit-full status bitmaps.
- `DAGB1_PERFCOUNTER_*`: performance counter result/configuration/select/trigger fields.
- `DAGB1_L1TLB_REG_RW` and `DAGB1_RESERVE1` through `DAGB1_RESERVE4`: L1 TLB register access controls and reserved full-register masks.
- `DAGB2_RDCLI0` through `DAGB2_RDCLI15`, followed by `DAGB2_RD_*` control, GMI, DAGB, clock, VC, credit, and pending registers.
- `DAGB2_WRCLI0` through `DAGB2_WRCLI15`, plus the beginning of `DAGB2_WR_CNTL`, `DAGB2_WR_GMI_CNTL`, `DAGB2_WR_ADDR_DAGB`, and `DAGB2_WR_OUTPUT_DAGB_MAX_BURST`.

## Control Flow

There is no runtime control flow in this chunk. The comments act as grouping markers for generated register definitions, not code branches.

Compile-time dependency flow is simple:

1. A C translation unit includes this header, usually alongside AMDGPU register offset headers.
2. Register accessor code selects a register offset from a companion header.
3. It uses these `__SHIFT` and `_MASK` constants to compose, extract, or update fields in 32-bit register values.

Because the macros are independent constants, this chunk does not enforce any ordering at compile time. Semantic ordering comes from hardware register programming sequences outside this file.

## State and Hardware Semantics

The chunk names hardware state rather than owning software state. The state can be grouped by function:

- Client routing and arbitration: `RDCLI*`/`WRCLI*` fields define virtual channel selection, TLB-credit participation, urgency thresholds, max/min bandwidth controls, OSD limiter enablement, and maximum outstanding depth. The repeated client layout uses `VIRT_CHAN` bits 0-2, `CHECK_TLB_CREDIT` bit 3, urgency nibbles at bits 4-11, bandwidth fields at bits 12-24/25, and `MAX_OSD` in the upper bits.
- Virtual-channel credits: `*_VC*_CNTL` registers expose storage credit, EA credit, max/min bandwidth enable/value, OSD limiter enable, and max OSD fields. Read and write VC control layouts are similar but not identical to client layouts.
- Pooled credits: `*_CNTL_MISC`, `*_TLB_CREDIT`, `*_RDRET_CREDIT_CNTL*`, `*_WR_DATA_CREDIT`, `*_WR_MISC_CREDIT`, `*_WR_OSD_CREDIT_CNTL*`, and `*_WR_ATOMIC_FIFO_CREDIT_CNTL1` define credit allocation among storage, EA, IO, GMI, pool, TLBs, read-return FIFO, OSD, data burst classes, and atomic FIFO paths.
- DAGB behavior: `*_ADDR_DAGB` and `*_DATA_DAGB` fields cover DAGB enable bits, jump-ahead behavior, self-initialization disable, and hardware identity fields. Output/address/data max-burst and lazy-timer registers divide a 32-bit value into eight 4-bit lanes, either by VC number or client number.
- Clock/power gating: `*_CGTT_CLK_CTRL`, `L1TLB_*_CGTT_CLK_CTRL`, `ATCVM_*_CGTT_CLK_CTRL`, and `DAGB1_CNTL_MISC2` expose on-delay/off-hysteresis, soft-stall override, light-sleep override controls, and individual clock-gating disable bits.
- Pending and occupancy status: `*_PENDING`, `FIFO_EMPTY`, `FIFO_FULL`, and `*_CREDITS_FULL` macros decode full-register or bitmap status fields.
- Error state: `DAGB1_FATAL_ERROR_STATUS0` through `STATUS3` decode valid bit, CID, address low/high, tag, VF/VFID, address space, IO, size, FED, operation, snoop, invalidation, NACK, read-only, memory log, and EOP state. `DAGB1_FATAL_ERROR_CLEAR` provides a single clear bit and `DAGB1_FATAL_ERROR_CNTL` provides a filter number field.
- Performance state: `DAGB1_PERFCOUNTER_LO/HI`, `DAGB1_PERFCOUNTER0_CFG` through `2_CFG`, and `DAGB1_PERFCOUNTER_RSLT_CNTL` define counter value, compare value, perf selection range, mode, enable, clear, start/stop triggers, enable-any, clear-all, and stop-on-saturate controls.
- L1 TLB register access: `DAGB1_L1TLB_REG_RW` defines write/read control bits, VMID exception interrupt control, write-data parity check, read-return check disable, and a wide reserved mask.

## Dependencies

Direct dependencies are implicit:

- The include guard and license are outside this chunk at the top of the file.
- Register address macros are not in this `*_sh_mask.h` file. Consumers must pair these field definitions with the corresponding MMHUB 1.7 offset/register headers.
- Register access helpers such as AMDGPU's `RREG32`, `WREG32`, `REG_SET_FIELD`, or generated field macros are external to this chunk. This header supplies only the raw bit positions and masks that those helpers use.
- Hardware behavior is defined by the MMHUB/DAGB block specification. The header does not state reset values, legal value ranges beyond mask width, side effects, write-one-to-clear behavior, or sequencing constraints.

The chunk is patterned after adjacent DAGB blocks. `DAGB1` definitions continue from earlier lines, while `DAGB2` begins at line 3601 with `// addressBlock: mmhub_dagb_dagbdec2`. The repeated layouts make cross-block consistency important: mismatches between DAGB0/DAGB1/DAGB2 definitions may indicate hardware generation differences or generator defects, but that cannot be proven from this chunk alone.

## Risks

- Boundary incompleteness: line 2366 begins after the `DAGB1_RD_VC1_CNTL` comment and after most of that register's shift fields. Any per-register summary for `DAGB1_RD_VC1_CNTL` must be merged with the previous chunk.
- Boundary incompleteness: line 4719 ends before `DAGB2_WR_OUTPUT_DAGB_MAX_BURST__VC6_MASK` and `__VC7_MASK`, which appear immediately after the requested range. Consumers of this chunk report should not treat `DAGB2_WR_OUTPUT_DAGB_MAX_BURST` as fully covered here.
- Macro-only type safety: values are untyped preprocessor constants. Call sites can combine the wrong register offset with a valid mask macro and still compile.
- Suffix and width assumptions: masks use `L` suffixes and are intended for 32-bit register fields. On platforms where `long` is wider than 32 bits, callers still need to preserve 32-bit register semantics.
- Full-width masks: several pending, snoop override, reserve, and counter fields use `0xFFFFFFFFL`; read-modify-write code must avoid accidentally overwriting status, reserved, or write-sensitive bits when these masks are used.
- Hardware side effects: fields named `CLEAR`, `ENABLE`, `DISABLE_*`, `LS_OVERRIDE*`, `FATAL_ERROR_CLEAR`, and `PERFCOUNTER*_CFG__CLEAR` likely have side effects when written. This header does not encode those side effects.
- Generated repetition risk: many register families repeat the same layout across 16 clients, 8 VCs, and multiple DAGB instances. A single generator or copy/paste error could affect many macros while remaining visually hard to spot.
- Reserved fields: `DAGB1_RESERVE*` and `DAGB1_L1TLB_REG_RW__RESERVE_MASK` expose reserved masks. External writers should not infer that reserved bits are safe to modify merely because a mask is defined.

## Unresolved Cross-Chunk References

- The start of `DAGB1_RD_VC1_CNTL` is outside this range. Lines before 2366 define its comment and the `STOR_CREDIT`, `EA_CREDIT`, `MAX_BW_ENABLE`, `MAX_BW`, `MIN_BW_ENABLE`, `MIN_BW`, and `OSD_LIMITER_ENABLE` shift fields.
- `DAGB1_RD_VC0_CNTL` is fully outside this range but shares the same VC control pattern as `DAGB1_RD_VC1_CNTL` through `DAGB1_RD_VC7_CNTL`.
- The complete `mmhub_dagb_dagbdec1` address block begins before this chunk. Earlier DAGB1 read-client and read-DAGB address/lazy-timer definitions are needed to describe the whole DAGB1 block.
- The `mmhub_dagb_dagbdec2` block continues after line 4719. The rest of `DAGB2_WR_OUTPUT_DAGB_MAX_BURST`, subsequent `DAGB2_WR_OUTPUT_DAGB_LAZY_TIMER`, write clock controls, write address/data DAGB timers, write VC controls, write credits, status/error/perf/reserve fields, and any later DAGB blocks are outside this chunk.
- Companion register offset definitions are not present in this source file chunk, so no absolute MMIO addresses can be resolved here.
- Actual AMDGPU call sites that read or write these macros are outside this file. This report cannot determine which fields are programmed during init, reset, power management, error handling, or performance counter setup.

## Summary

This chunk is a generated field-definition segment for MMHUB 1.7 DAGB register programming. It supplies the bit-level API for DAGB1 read/write controls, DAGB1 status/error/performance fields, and the beginning of DAGB2 read/write controls. Its main integration value is precise mapping of hardware register fields to shift/mask constants; its main risks are boundary-split registers, lack of type/semantic safety, and side-effect-sensitive hardware fields that require correct use by external register access code.
