# Chunk Research: chunk_28f0525d3ef2_0001

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_3_0_0_sh_mask.h`
Line range: 1-2378

## Scope

This chunk is the opening portion of an AMDGPU generated register field header for MMHUB 3.0.0. It contains the copyright/license block, include guard `_mmhub_3_0_0_SH_MASK_HEADER`, and the beginning of address block `mmhub_dagbdec`. The body is a flat list of C preprocessor macros that define bit shifts and masks for hardware register fields. There are no functions, types, data objects, inline helpers, runtime branches, or direct hardware accesses in this chunk.

## APIs Exposed

The public API is entirely macro-based. For each register field, the header exports:

- `<REGISTER>__<FIELD>__SHIFT`: the field start bit, expressed as a hexadecimal integer.
- `<REGISTER>__<FIELD>_MASK`: the field mask, usually a 32-bit hexadecimal literal with an `L` suffix.

Consumers are expected to combine these definitions with register addresses from companion headers, commonly by shifting values into place and masking or extracting fields. The macros are not self-contained read/write APIs; they only provide bit layout constants.

Major register groups visible in this chunk:

- `DAGB0_RDCLI0` through `DAGB0_RDCLI23`: read client virtual-channel, TLB-credit checking, urgency, max/min bandwidth, and outstanding-request limiter fields.
- `DAGB0_RD_*`: read-side arbitration/control fields, including client and VC bandwidth windows, IO/GMI priority overrides, address DAGB enable/jump settings, clock-gating controls, per-client max burst and lazy timer tables, VC controls, TLB/return credits, pending-state bitmaps, and no-allocate overrides.
- `DAGB0_WRCLI0` through `DAGB0_WRCLI23`: write client fields mirroring the read client pattern.
- `DAGB0_WR_*`: write-side control, IO/GMI overrides, address/data DAGB settings, clock controls, per-client address/data burst and timer tables, VC controls, TLB/data/misc credits, FIFO credit controls, write pending-state bitmaps, GPU snoop overrides, and no-allocate overrides.
- `DAGB0_DAGB_DLY`, `DAGB0_CNTL_MISC`, and `DAGB0_CNTL_MISC2`: general DAGB delay, bandwidth initialization, busy override, swap, parity, and fine-grained clock-gating related field constants.
- Status/performance groups: `DAGB0_FIFO_EMPTY`, `DAGB0_FIFO_FULL`, `DAGB0_RD_CREDITS_FULL`, `DAGB0_WR_CREDITS_FULL`, `DAGB0_PERFCOUNTER_LO`, `DAGB0_PERFCOUNTER_HI`, `DAGB0_PERFCOUNTER0_CFG` through `DAGB0_PERFCOUNTER2_CFG`, and `DAGB0_PERFCOUNTER_RSLT_CNTL`.
- `DAGB0_L1TLB_REG_RW` and `DAGB0_RESERVE1` through `DAGB0_RESERVE4`: L1 TLB register read/write control and reserved full-width fields.
- `DAGB0_SDP_*`: SDP read bandwidth control, priority overrides, read/write priority maps, client-to-SDP VC maps, enable/credits/tag reserve/VC credit reserve controls, error status, request control, misc controls, arbitration controls, fatal error control/clear/status, and the beginning of SDP clock-gating control.

## Control Flow

There is no executable control flow. Inclusion is controlled only by the standard header guard:

- Lines 22-23 start `_mmhub_3_0_0_SH_MASK_HEADER`.
- The matching guard close is outside this chunk, so later chunks must confirm the file terminates normally.

Semantically, downstream control flow may depend on these macros when driver code configures MMHUB registers, polls pending/status bits, or decodes fatal error status. That behavior is not present in this source slice.

## State Represented

The macros model hardware register state for `DAGB0` in the MMHUB DAGB decoder block:

- Client scheduling state: virtual channel assignment, urgent high/low thresholds, bandwidth limits, OSD limiters, and max outstanding settings for 24 read clients and 24 write clients.
- Arbitration and priority state: round-robin flags, priority override entries, common priority fields, VC priority tables, and read/write switching controls.
- Credit state: TLB credits, VC return credits, storage pool credits, write data credits, atomic credits, FIFO pool credits, SDP response credits, tag reserve values, and VC credit reservations.
- Clock/power state: read, write, L1TLB, and SDP clock-gating delay/hysteresis/busy override fields.
- Pending/busy state: full-width pending bitmaps for read and write client pipelines, FIFO empty/full fields, credit-full fields, and request-blocked/error-busy bits.
- Error/diagnostic state: SDP response status and parity/fatal interrupt controls, fatal error address/tag/VF/operation attributes, and performance counter select/trigger/enable/clear fields.
- Override state: no-allocate, GPU snoop, request pass posted-write, request chaining, and busy override fields.

The file does not allocate or mutate software state. State names correspond to hardware bitfields that other code may read or write.

## Dependencies

This chunk has no `#include` directives and depends only on the C preprocessor. Practical dependencies are external:

- Companion register offset/address headers are needed to know which MMIO register each mask applies to.
- AMDGPU register access helpers are needed to use these masks safely in driver code.
- The surrounding generated header format is assumed by any scripts or code that parse names ending in `__SHIFT` and `_MASK`.

The macros use long integer suffixes (`L`) for masks, which is consistent with surrounding AMD register headers but can matter for type promotion in consumers.

## Risks and Edge Cases

- This is generated hardware-description data. A single incorrect mask or shift silently corrupts MMIO programming or status decoding.
- Many groups are highly repetitive (`RDCLI*`, `WRCLI*`, VC controls, per-client burst/timer tables). Manual edits are high risk because copy/paste errors are hard to detect in review.
- Full-width masks such as `0xFFFFFFFFL` expose whole-register bitmaps. Consumers must not assume every bit maps to a valid implemented client unless the matching hardware documentation or address header confirms it.
- Reserved fields such as `DAGB0_RESERVE*` should be treated conservatively by consumers; writing reserved bits can be unsafe even though the mask is full width.
- Several control bits have hardware-side side effects by name, including `CLEAR`, `CLEAR_ALL`, `BUSY_OVERRIDE`, `BLOCK_REQUESTS`, fatal-error clear/status fields, parity checks, and clock-gating disable/override fields. This header does not document sequencing requirements.
- The chunk boundary splits an active register definition, so line-range-local analysis cannot treat `DAGB0_SDP_CGTT_CLK_CTRL` as complete.

## Unresolved Cross-Chunk References

- `DAGB0_SDP_CGTT_CLK_CTRL` starts at line 2372 and is incomplete in this chunk. Lines 2373-2378 include shift definitions and only `ON_DELAY_MASK`; the remaining masks continue after line 2378.
- The closing `#endif` for `_mmhub_3_0_0_SH_MASK_HEADER` is outside this chunk.
- Register addresses, reset defaults, enumerated field meanings, and all users of these macros are outside this chunk, likely in companion MMHUB register headers and AMDGPU MMHUB initialization/error-handling code.
