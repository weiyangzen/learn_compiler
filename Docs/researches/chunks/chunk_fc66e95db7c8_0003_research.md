# Chunk Research: chunk_fc66e95db7c8_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_sh_mask.h`
Line range: 4727-7105

## Scope and Role

This chunk is a generated AMD MMHUB 9.4.1 register bitfield header segment. It contains preprocessor constants only: there are no functions, structs, enums, executable statements, or local include directives in the requested range.

The visible macros define register-field `_SHIFT` and `_MASK` constants for the DAGB decoder/register families. The range starts inside the `DAGB2_WR_VC2_CNTL` field list, completes the tail of `DAGB2`, contains a full `addressBlock: mmhub_dagb_dagbdec3` block for `DAGB3`, and ends inside the opening read-side control definitions for `DAGB4`.

## Visible APIs and Register Surface

- `DAGB2_WR_VC2_CNTL` tail at lines 4727-4741 completes the write virtual-channel 2 field definitions visible from the previous chunk: `EA_CREDIT`, max/min bandwidth enable/value fields, OSD limiter enable, `MAX_OSD`, and masks for those plus `STOR_CREDIT`.
- `DAGB2_WR_VC3_CNTL` through `DAGB2_WR_VC7_CNTL` define the same write virtual-channel control shape: `STOR_CREDIT`, `EA_CREDIT`, `MAX_BW_ENABLE`, `MAX_BW`, `MIN_BW_ENABLE`, `MIN_BW`, `OSD_LIMITER_ENABLE`, and `MAX_OSD`.
- `DAGB2_WR_CNTL_MISC`, `DAGB2_WR_TLB_CREDIT`, `DAGB2_WR_DATA_CREDIT`, and `DAGB2_WR_MISC_CREDIT` expose write-side pool credits, IO EA credits, legacy coherency mode bits, UTCL2 client id, TLB0-TLB5 credits, data burst/dlock credits, atomic credit, dlock virtual-channel number, and OSD credits.
- `DAGB2_WRCLI_*_PENDING` and DBUS pending registers expose full-width `BUSY` masks for ask/go/global-send/TLB/OARB/OSD and DBUS ask/go paths. `DAGB2_WRCLI_GPU_SNOOP_OVERRIDE` and `_VALUE` expose full-width `ENABLE` fields.
- `DAGB2_DAGB_DLY`, `DAGB2_CNTL_MISC`, and `DAGB2_CNTL_MISC2` cover delay/client/position fields, EA virtual-channel remaps 0-7, bandwidth timing fields, urgent boost/halt, clock-gating disables, EA request busy disables, swap control, and RDRET FIFO perf/dlock credits.
- `DAGB2_FIFO_EMPTY`, `DAGB2_FIFO_FULL`, `DAGB2_WR_CREDITS_FULL`, and `DAGB2_RD_CREDITS_FULL` define status masks for FIFO and credit fullness/emptiness.
- `DAGB2_PERFCOUNTER_LO`, `DAGB2_PERFCOUNTER_HI`, `DAGB2_PERFCOUNTER0_CFG` through `DAGB2_PERFCOUNTER2_CFG`, and `DAGB2_PERFCOUNTER_RSLT_CNTL` define performance counter value, compare, selection, mode, enable/clear, trigger, clear-all, and stop-on-saturate controls.
- `DAGB2_RESERVE0` through `DAGB2_RESERVE13` are full-width reserve fields.
- `DAGB3_RDCLI0` through `DAGB3_RDCLI15` define read-client arbitration/configuration fields: `VIRT_CHAN`, `CHECK_TLB_CREDIT`, high/low urgency thresholds, max/min bandwidth enable/value, OSD limiter enable, and `MAX_OSD`.
- `DAGB3_RD_CNTL`, `DAGB3_RD_GMI_CNTL`, and `DAGB3_RD_ADDR_DAGB` define read path clock/window, IO level, shared-VC, GMI credit/level/burst/lazy-timer, DAGB enable, jump-ahead, self-init disable, and `WHOAMI` fields.
- `DAGB3_RD_OUTPUT_DAGB_*`, `DAGB3_RD_ADDR_DAGB_MAX_BURST*`, and `DAGB3_RD_ADDR_DAGB_LAZY_TIMER*` define 4-bit packed VC/client burst and lazy-timer slots for VCs 0-7 and clients 0-15.
- `DAGB3_RD_CGTT_CLK_CTRL`, `DAGB3_L1TLB_RD_CGTT_CLK_CTRL`, and `DAGB3_ATCVM_RD_CGTT_CLK_CTRL` define clock-gating timing and override fields for read, L1TLB read, and ATCVM read paths.
- `DAGB3_RD_VC0_CNTL` through `DAGB3_RD_VC7_CNTL`, `DAGB3_RD_CNTL_MISC`, and `DAGB3_RD_TLB_CREDIT` mirror the virtual-channel, miscellaneous credit, and TLB credit structures used by other DAGB read/write paths.
- `DAGB3_RDCLI_*_PENDING` exposes full-width read-client pending/busy status for ask/go/global-send/TLB/OARB/OSD.
- `DAGB3_WRCLI0` through `DAGB3_WRCLI15`, `DAGB3_WR_CNTL`, `DAGB3_WR_GMI_CNTL`, and `DAGB3_WR_ADDR_DAGB` repeat the client arbitration, global control, GMI, and DAGB enable/jump-ahead layout for the write path.
- `DAGB3_WR_OUTPUT_DAGB_*`, `DAGB3_WR_ADDR_DAGB_*`, `DAGB3_WR_DATA_DAGB`, and `DAGB3_WR_DATA_DAGB_*` define write output, address DAGB, and data DAGB burst/lazy-timer controls over VCs and clients.
- `DAGB3_WR_VC0_CNTL` through `DAGB3_WR_VC7_CNTL`, `DAGB3_WR_CNTL_MISC`, `DAGB3_WR_TLB_CREDIT`, `DAGB3_WR_DATA_CREDIT`, and `DAGB3_WR_MISC_CREDIT` define write-side virtual-channel credits, pool/TLB/data/misc credits, legacy coherency mode bits, UTCL2 id, and RDRET FIFO credits.
- `DAGB3_WRCLI_*_PENDING`, DBUS pending, GPU snoop override/value, delay, miscellaneous controls, FIFO/credit status, performance counters, and reserve registers repeat the visible `DAGB2` tail pattern for the complete `DAGB3` block.
- `addressBlock: mmhub_dagb_dagbdec4` begins at line 6749. This chunk includes `DAGB4_RDCLI0` through `DAGB4_RDCLI15`, `DAGB4_RD_CNTL`, and the first four `DAGB4_RD_GMI_CNTL` shift macros before ending.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is generated declaration order, grouped by register comments and address block comments.

The implicit use flow is compile-time register composition: driver code includes this header, selects a register field macro, shifts a value by `__SHIFT`, masks with `__MASK`, and combines the result with companion register address macros from generated offset headers. The repeated `DAGB{2,3,4}` and read/write/client suffixes indicate that external code can use the same bit layout across multiple DAGB instances and paths, but that generic behavior is not implemented in this chunk.

## State and Data Model

- The chunk models hardware register bitfields, not software-owned mutable state.
- Every visible register field is represented by one `_SHIFT` macro and one `_MASK` macro when the field is complete within the range. The only incomplete visible field group is `DAGB4_RD_GMI_CNTL`, where the line range ends after the shift macros and before the masks.
- Numeric values are 32-bit register bit positions and masks, usually emitted with an `L` suffix on masks.
- Client and VC packing is highly regular. VC/client max-burst and lazy-timer registers pack eight 4-bit fields per 32-bit register. Virtual-channel control registers pack credit, bandwidth, and OSD limiter fields into one word.
- Pending, snoop override, reserve, and counter-low registers frequently use full-width `0xFFFFFFFFL` masks, so callers must preserve intended access semantics from the hardware spec rather than assuming all full-width fields are safe writes.
- `DAGB3` is the only complete decoder block visible in this chunk. `DAGB2` and `DAGB4` are partial due to chunk boundaries.

## Dependencies

- This header depends on earlier/later parts of the same generated file for the include guard and for adjacent bitfield groups that are split by chunking.
- Register address macros are not defined here. The visible field macros pair with generated offset headers such as `mmhub_9_4_1_offset.h` or related MMHUB offset variants that define `regDAGB...` register addresses and base indices.
- Consumers depend on exact macro names; there is no typed API, namespace guard beyond macro prefixes, or compile-time validation that a `_SHIFT` and `_MASK` pair is used with the matching register.
- The field names encode AMD MMHUB/DAGB concepts such as EA/STOR credits, UTCL2 CID, GMI, ATCVM, L1TLB, OSD, DBUS, virtual channels, read/write clients, clock gating, and performance counters. Correct interpretation requires the hardware register specification or generated source database outside this chunk.
- Runtime read/modify/write behavior, reset sequencing, clock-gating policy, perf-counter programming, and debug/status polling are implemented elsewhere in the AMDGPU driver; this chunk only supplies constants.

## Risks and Invariants

- The range starts mid-register at `DAGB2_WR_VC2_CNTL`, so its `STOR_CREDIT__SHIFT` and earlier context are outside this chunk. The mask is visible, which can make a local-only parser report an apparent unmatched field.
- The range ends mid-register at `DAGB4_RD_GMI_CNTL`; masks and subsequent DAGB4 read/write fields are in the following chunk.
- Many groups are copy-patterned across DAGB instances, directions, and client numbers. A single generator or transcription error would be hard to detect by compilation unless a consumer references the missing or misspelled macro.
- Ad hoc scripts that infer field widths must compute them from masks, not from adjacent shifts, because some fields are separated by reserved bits and not all visible groups are complete.
- Full-width masks on pending, override, reserve, and counter registers are not evidence of identical semantics. Some are status fields, some may be control/override fields, and some are reserved placeholders.
- The macros do not encode access permissions, reset values, side effects, volatile behavior, or whether a field is read-only/write-only/write-one-to-clear. Any register access code must get that information from the hardware spec or higher-level driver tables.
- Mask literals use `L`; on unusual build environments where `long` width differs from expected kernel assumptions, consumers should still treat these as 32-bit register masks.

## Unresolved Cross-Chunk References

- The previous chunk is needed to complete `DAGB2_WR_VC2_CNTL` and the earlier `DAGB2` read/write/client layout.
- The next chunk is needed to complete `DAGB4_RD_GMI_CNTL` and the rest of `DAGB4` read/write/control/status definitions.
- Companion offset macros for this same ASIC generation are outside this chunk and are required to map these bitfields to concrete MMIO register addresses.
- Driver call sites that use these fields for bandwidth programming, credit configuration, clock-gating control, perf-counter setup, pending polling, or debug dumps are outside this generated header.
- The generator source or hardware register database is not visible, so repeated layouts can be described but not independently validated from this chunk alone.
