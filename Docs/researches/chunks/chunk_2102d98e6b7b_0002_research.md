# Chunk Research: chunk_2102d98e6b7b_0002

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_8_0_sh_mask.h`
Line range: 2368-4721

## Scope

This chunk is part of a generated AMD MMHUB 1.8.0 register field mask/shift header. It contains only C preprocessor constants, not executable code. The exported API surface is a large set of `#define` symbols with the forms:

- `<REGISTER>__<FIELD>__SHIFT`: bit offset for packing or extracting a hardware register field.
- `<REGISTER>__<FIELD>_MASK`: bit mask for the same field.

The range begins in the middle of the `DAGB1_RD_VC4_CNTL` register definition and ends in the middle of `DAGB2_WR_ADDR_DAGB_LAZY_TIMER0`. Complete per-register coverage for those two boundary registers requires adjacent chunks.

## APIs And Macro Surface

The visible symbols primarily describe DAGB read/write client configuration, credit accounting, status, error, and performance-monitor registers for the `aid_mmhub_dagb_dagbdec1` and the beginning of `aid_mmhub_dagb_dagbdec2` address blocks.

Major groups in this chunk:

- `DAGB1_RD_VC4_CNTL` tail plus complete `DAGB1_RD_VC5_CNTL` through `DAGB1_RD_VC7_CNTL`: read virtual-channel credit, bandwidth, and outstanding-request fields.
- `DAGB1_RD_CNTL_MISC`, `DAGB1_RD_TLB_CREDIT`, `DAGB1_RD_RDRET_CREDIT_CNTL`, and `DAGB1_RD_RDRET_CREDIT_CNTL2`: read-side pool, TLB, return FIFO, IO/GMI, and virtual-channel credit fields.
- `DAGB1_RDCLI_*_PENDING`, `DAGB1_RDCLI_NOALLOC_OVERRIDE`, and `DAGB1_RDCLI_NOALLOC_OVERRIDE_VALUE`: full-width pending/busy bitmaps and client no-allocate override enable/value fields.
- `DAGB1_WRCLI0` through `DAGB1_WRCLI15`: per-write-client virtual channel, TLB credit checking, urgent thresholds, max/min bandwidth controls, OSD limiter, and max outstanding fields.
- `DAGB1_WR_CNTL`, `DAGB1_WR_GMI_CNTL`, `DAGB1_WR_ADDR_DAGB`, `DAGB1_WR_DATA_DAGB`, output-DAGB, address-DAGB, and data-DAGB max-burst/lazy-timer registers: write path timing, burst, jump-ahead, DAGB enable, client, and virtual-channel tuning.
- `DAGB1_WR_VC0_CNTL` through `DAGB1_WR_VC7_CNTL`: write virtual-channel credit and bandwidth fields using the same layout as read virtual-channel controls.
- `DAGB1_WR_CNTL_MISC`, `DAGB1_WR_TLB_CREDIT`, `DAGB1_WR_DATA_CREDIT`, `DAGB1_WR_MISC_CREDIT`, `DAGB1_WR_OSD_CREDIT_CNTL1/2`, and `DAGB1_WR_ATOMIC_FIFO_CREDIT_CNTL1`: write pool, TLB, data, OSD, deadlock, and atomic FIFO credit sizing.
- `DAGB1_WRCLI_GPU_SNOOP_OVERRIDE` and `DAGB1_WRCLI_GPU_SNOOP_OVERRIDE_VALUE`: 16-bit write-client snoop override enable/value bitmaps.
- `DAGB1_WRCLI_*_PENDING`, including DBUS ask/go pending: write-side pending/busy bitmaps.
- `DAGB1_DAGB_DLY`, `DAGB1_CNTL_MISC`, and `DAGB1_CNTL_MISC2`: DAGB delay selector fields, EA virtual-channel remaps, bandwidth-cycle parameters, urgent controls, clock-gating disables, busy-disable bits, swap control, HDP CID, and read-return FIFO deadlock credits.
- `DAGB1_FATAL_ERROR_*`: fatal-error filter, clear, and status fields for valid bit, CID, address, tag, VF/VFID, space/IO/size/debug/fed flags, noalloc, unit ID, op, security level, TMZ, snoop, invalidate, NACK, read-only, memlog, and EOP status.
- `DAGB1_FIFO_EMPTY`, `DAGB1_FIFO_FULL`, `DAGB1_WR_CREDITS_FULL`, and `DAGB1_RD_CREDITS_FULL`: packed hardware status bitmaps.
- `DAGB1_PERFCOUNTER_LO/HI`, `DAGB1_PERFCOUNTER0_CFG`, `DAGB1_PERFCOUNTER1_CFG`, `DAGB1_PERFCOUNTER2_CFG`, and `DAGB1_PERFCOUNTER_RSLT_CNTL`: performance counter values, compare value, selectors, modes, enable/clear controls, start/stop triggers, and stop-on-saturate control.
- `DAGB1_L1TLB_REG_RW`: L1 TLB register read/write control, VMID exception interrupt control, write-data parity check, disable read-return check, and reserved field.
- `DAGB2_RDCLI0` through `DAGB2_RDCLI15`, `DAGB2_RD_*`, `DAGB2_RD_VC0_CNTL` through `DAGB2_RD_VC7_CNTL`, and `DAGB2_RDCLI_*_PENDING`: the corresponding DAGB2 read path and read-client fields.
- `DAGB2_WRCLI0` through `DAGB2_WRCLI15`, `DAGB2_WR_CNTL`, `DAGB2_WR_GMI_CNTL`, `DAGB2_WR_ADDR_DAGB`, `DAGB2_WR_OUTPUT_DAGB_*`, `DAGB2_WR_CGTT_CLK_CTRL`, `DAGB2_L1TLB_WR_CGTT_CLK_CTRL`, `DAGB2_ATCVM_WR_CGTT_CLK_CTRL`, and the beginning of `DAGB2_WR_ADDR_DAGB_MAX_BURST0`/`DAGB2_WR_ADDR_DAGB_LAZY_TIMER0`: the beginning of the DAGB2 write path mirror.

Common field layouts repeat across many registers:

- Per-client `RDCLI`/`WRCLI` registers pack `VIRT_CHAN`, `CHECK_TLB_CREDIT`, `URG_HIGH`, `URG_LOW`, `MAX_BW_ENABLE`, `MAX_BW`, `MIN_BW_ENABLE`, `MIN_BW`, `OSD_LIMITER_ENABLE`, and `MAX_OSD`.
- Virtual-channel control registers pack `STOR_CREDIT`, `EA_CREDIT`, max/min bandwidth enable/value, OSD limiter enable, and max OSD.
- Max-burst and lazy-timer tables pack eight 4-bit client or virtual-channel fields per register at shifts `0x0`, `0x4`, `0x8`, `0xc`, `0x10`, `0x14`, `0x18`, and `0x1c`.
- Clock-gating control registers pack `ON_DELAY`, `OFF_HYSTERESIS`, `LS_ASSERT_HYSTERESIS`, `LS_OVERRIDE`, and `SOFT_OVERRIDE`.

## Control Flow

There is no runtime control flow in this chunk. The ordering is declarative and mirrors the hardware register block layout:

1. Finish the prior chunk's `DAGB1_RD_VC4_CNTL`, then define the rest of the DAGB1 read virtual-channel and read credit/pending controls.
2. Define DAGB1 write-client, write-channel, write credit, pending, miscellaneous, error, status, performance counter, and L1TLB control masks.
3. Transition at line 3539 to `// addressBlock: aid_mmhub_dagb_dagbdec2`.
4. Define DAGB2 read-client/read-channel controls and pending status.
5. Begin DAGB2 write-client and write output/clock-gating/address-DAGB controls before the chunk cuts off mid-register.

Runtime behavior is supplied by downstream driver code that combines these masks with MMIO register addresses and register access helpers. This file only defines bit positions.

## State Modeled By This Chunk

The macros model hardware-visible MMHUB DAGB state:

- Client routing and arbitration state: `VIRT_CHAN`, urgent thresholds, max/min bandwidth windows, OSD limiter state, max outstanding limits, share-VC settings, IO level override/compliance fields, and jump-ahead controls.
- Credit state: STOR/EA/IO/GMI/pool credits, TLB credits, read-return FIFO credits, data burst credits, OSD credits, atomic FIFO credits, deadlock VC credits, and credit-full status bitmaps.
- Pending/busy state: read and write client ask/go/global-send/TLB/OARB/OSD pending bitmaps plus write DBUS ask/go pending bitmaps.
- DAGB enable and timing state: DAGB enable masks, self-init disable, WHOAMI, jump mode, output DAGB max burst/lazy timer, address/data DAGB per-client max burst/lazy timer, and DAGB delay selection.
- Clock/power-related state: read/write, L1TLB, and ATCVM CGTT clock-control delay/hysteresis/override fields, plus DAGB1 miscellaneous clock-gating disable bits.
- Error and diagnostic state: DAGB1 fatal error filter/clear/status registers, FIFO empty/full masks, write/read credits full masks, performance counter configuration/results, and L1TLB register read/write diagnostics.
- Client override state: DAGB1 read no-allocate override enable/value fields and write GPU snoop override enable/value fields.

## Dependencies

These macros are meaningful only with matching register address definitions, expected to live in the companion MMHUB 1.8.0 address header for the same ASIC register block, such as `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_8_0_d.h`. The mask names in this chunk correspond to register-name comments like `DAGB1_WRCLI0` and `DAGB2_RD_CNTL`; code must pair them with the matching `mm...` address symbols from the address header.

Downstream AMDGPU code normally consumes generated mask headers through register access patterns that read a register, clear or set `_MASK` bits, shift field values by `__SHIFT`, and write the result back. This chunk does not define helper macros, enums, register addresses, initialization values, or polling sequences.

The chunk also depends on the naming and layout continuity of adjacent chunks. The first visible lines are only the tail fields of `DAGB1_RD_VC4_CNTL`, and the final visible lines are only part of `DAGB2_WR_ADDR_DAGB_LAZY_TIMER0`.

## Risks And Edge Cases

- Boundary incompleteness: `DAGB1_RD_VC4_CNTL` lacks its earlier fields in this chunk, and `DAGB2_WR_ADDR_DAGB_LAZY_TIMER0` lacks client 4-7 masks after line 4721. A merger must not treat either register as fully summarized from this chunk alone.
- Repetition risk: DAGB1 and DAGB2 contain many near-identical read/write client and VC field layouts. Automated consumers can accidentally mix DAGB1/DAGB2 prefixes or read/write prefixes while still compiling because the macro names are valid.
- Generated macro parsing risk: field names include double underscores before `SHIFT` but single `_MASK` suffixes for masks. Parsers should distinguish hardware field names from the suffix and should not assume every register has both complete shift and mask lists inside this chunk.
- Hardware tuning sensitivity: bandwidth, urgent, OSD, credit, and max outstanding fields affect arbitration and flow control. Incorrect values can cause performance regressions, stalls, or deadlock-like behavior in the memory hub.
- Status versus control ambiguity: full-width `BUSY`, `EMPTY`, `FULL`, and fatal status masks look like ordinary bitfields but are likely read/status or clear/status registers. Driver writes need hardware-specific semantics not present here.
- Reserved/debug risk: `DAGB1_L1TLB_REG_RW__RESERVE_MASK` and diagnostic/error/performance controls expose low-level hardware paths. Blind writes to reserved or debug fields can cause undefined hardware behavior.
- Interrupt/error handling sensitivity: fatal-error status and clear fields require ordering and acknowledgement rules that are not described by this generated header.

## Unresolved Cross-Chunk References

- The start of `DAGB1_RD_VC4_CNTL` is before line 2368, so this chunk cannot provide the full field set for that register.
- The continuation of `DAGB2_WR_ADDR_DAGB_LAZY_TIMER0` is after line 4721, so client 4-7 mask definitions and subsequent DAGB2 write address/data/VC/misc/error/perf fields are unresolved here.
- The `aid_mmhub_dagb_dagbdec1` address-block marker is before this chunk; only the `aid_mmhub_dagb_dagbdec2` transition is visible at line 3539.
- Register offsets, reset values, access permissions, and any enum meanings for multi-bit fields such as `VIRT_CHAN`, `IO_LEVEL`, `SHARE_VC_NUM`, `PERF_MODE`, `START_TRIGGER`, `STOP_TRIGGER`, `OP`, and `SECLEVEL` are not defined in this chunk.
- Runtime sequencing for credit programming, pending-bit polling, fatal-error clearing, performance-counter capture, CGTT clock-control updates, and L1TLB register access is outside this header and must be recovered from driver code or hardware documentation.
