# Chunk Research: chunk_3a61cb4d77d8_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_3_0_sh_mask.h`
Line range: 1-2368

## Scope

This chunk is the opening slice of the generated AMD MMHUB 9.3.0 shift/mask header for the `mmhub_dagbdec` address block. It begins with the AMD MIT-style license, opens the `_mmhub_9_3_0_SH_MASK_HEADER` include guard, and defines C preprocessor constants for register bitfield shifts and masks.

The range is data-only preprocessor content. It contains no functions, structs, enums, inline helpers, or executable statements. The visible definitions cover all `DAGB0` read-side and write-side client, virtual-channel, credit, pending, miscellaneous, FIFO, performance-counter, and reserve fields, then continue into the start of `DAGB1` read-side fields through the first two mask definitions of `DAGB1_RD_CNTL_MISC`. The full file has 10,265 lines, so this chunk is not a complete standalone header.

## APIs And Data Defined

- The public API surface is a large set of `#define` constants named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- The chunk contains 2,179 visible `#define` lines: 1,091 `__SHIFT` macros, 1,088 `_MASK` macros, plus the include guard macro. The shift/mask imbalance is caused by the chunk ending inside `DAGB1_RD_CNTL_MISC`, after two masks but before the remaining masks.
- All visible constants are integer literals, mostly 32-bit mask values with an `L` suffix. Consumers use the shifts and masks when composing, extracting, or updating fields in MMIO register values.
- Repeated client-control register shapes appear for `DAGB0_RDCLI0` through `DAGB0_RDCLI15`, `DAGB0_WRCLI0` through `DAGB0_WRCLI15`, and `DAGB1_RDCLI0` through `DAGB1_RDCLI15`. These expose fields such as `VIRT_CHAN`, `CHECK_TLB_CREDIT`, `URG_HIGH`, `URG_LOW`, `MAX_BW_ENABLE`, `MAX_BW`, `MIN_BW_ENABLE`, `MIN_BW`, `OSD_LIMITER_ENABLE`, and `MAX_OSD`.
- Read/write global DAGB control registers define scheduling and credit fields: `SCLK_FREQ`, bandwidth windows, I/O level override/compliance, shared VC count, GMI `EA_CREDIT`, GMI `LEVEL`, `MAX_BURST`, `LAZY_TIMER`, DAGB enable, jump-ahead, self-init disable, and `WHOAMI`.
- Output, address, and data DAGB burst/timer packing registers expose per-VC or per-client 4-bit nibbles: `VC0` through `VC7` and `CLIENT0` through `CLIENT15`.
- Clock-gating and light-sleep control registers appear for read and write paths: `DAGB0_RD_CGTT_CLK_CTRL`, `DAGB0_L1TLB_RD_CGTT_CLK_CTRL`, `DAGB0_ATCVM_RD_CGTT_CLK_CTRL`, `DAGB0_WR_CGTT_CLK_CTRL`, `DAGB0_L1TLB_WR_CGTT_CLK_CTRL`, and `DAGB0_ATCVM_WR_CGTT_CLK_CTRL`. Their fields cover `ON_DELAY`, `OFF_HYSTERESIS`, `SOFT_STALL_OVERRIDE`, and `LS_OVERRIDE*` bits.
- Virtual-channel control registers `DAGB0_RD_VC0_CNTL` through `DAGB0_RD_VC7_CNTL`, `DAGB0_WR_VC0_CNTL` through `DAGB0_WR_VC7_CNTL`, and `DAGB1_RD_VC0_CNTL` through `DAGB1_RD_VC7_CNTL` define storage/EA credit, bandwidth limiter, and outstanding request fields.
- Pending and status registers expose full-width or packed busy/full/empty state: `RDCLI_*_PENDING`, `WRCLI_*_PENDING`, `WRCLI_DBUS_*_PENDING`, `FIFO_EMPTY`, `FIFO_FULL`, `WR_CREDITS_FULL`, and `RD_CREDITS_FULL`.
- `DAGB0_CNTL_MISC` and `DAGB0_CNTL_MISC2` expose VC remap, bandwidth timing, urgency boost/halt, clock-gating disable, EA busy disable, and swap-control fields.
- `DAGB0_PERFCOUNTER_LO`, `DAGB0_PERFCOUNTER_HI`, `DAGB0_PERFCOUNTER0_CFG` through `DAGB0_PERFCOUNTER2_CFG`, and `DAGB0_PERFCOUNTER_RSLT_CNTL` define performance counter value, compare, select, mode, enable, clear, trigger, and saturate-control fields.
- `DAGB0_RESERVE0` through `DAGB0_RESERVE17` each expose a full-width `RESERVE` field, preserving generated register-map placeholders.

## Control Flow

There is no runtime control flow in this chunk. The macros are compile-time constants used by downstream C code that reads, writes, or updates MMIO registers.

The typical consuming flow is:

1. A MMHUB implementation includes the matching generated offset header and shift/mask header for the ASIC family.
2. Register access macros compute an MMIO address from the offset header, then use these shift/mask macros to isolate or compose a register field.
3. Read-modify-write helpers clear a field with `~FIELD_MASK`, shift the new value by `FIELD__SHIFT`, mask it, and write the updated register value.
4. Status and busy paths test packed mask bits from pending, FIFO, credit, or performance counter registers.

This chunk therefore influences control flow indirectly. An incorrect mask or shift can make later branches observe the wrong hardware state, leave a clock-gating disable bit set, program the wrong VC/credit/bandwidth field, or fail to clear/enable a performance counter.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants describe hardware register bit layout for MMHUB/DAGB state.
- Consumer-visible state includes client-to-virtual-channel routing, TLB credit checking, urgency thresholds, bandwidth limiters, outstanding request limits, GMI credits, DAGB enable/self-init behavior, per-client burst/lazy-timer settings, VC storage and EA credits, write data credits, miscellaneous write/atomic/OSD credits, FIFO and credit status, clock-gating controls, VC remapping, and DAGB performance counters.
- Many fields are packed into fixed bit positions across repeated instances. The repeated shapes are part of the generated ABI: software may use one macro family as a template for several clients, VCs, or DAGB instances.
- Full-width masks such as pending `BUSY`, performance counter low value, and reserve fields intentionally cover all 32 bits.

## Dependencies

- The companion offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_3_0_offset.h`; this shift/mask header does not define register addresses.
- Register access depends on AMDGPU MMIO helpers and generated SoC register macros, typically using `RREG32_SOC15`, `WREG32_SOC15`, or read-modify-write helpers around MMHUB registers.
- Similar MMHUB files for other ASIC generations contain closely related DAGB definitions. Some fields are identical across generations, but variants differ; for example, other MMHUB 3.x/4.x headers use a smaller `DAGB0_RD_CNTL` field set with `VC_ROUNDROBIN_EN`, while this 9.3.0 chunk includes `SCLK_FREQ` and I/O level fields.
- The source tree search did not show a direct textual include of `mmhub_9_3_0_sh_mask.h` in the visible C files, so this header may be generated for ASIC coverage, included indirectly by build-specific generated headers, or unused in this subset.
- Field names are tied to hardware documentation or a register database that is not present in this chunk.

## Risks And Invariants

- The main invariant is exact register-map fidelity. A one-bit shift or mask error can silently program the wrong hardware field.
- Shift and mask macros must remain paired by exact register and field name. The requested range ends inside `DAGB1_RD_CNTL_MISC`, so chunk-local validation must allow its remaining masks to appear in the next chunk.
- Repeated client and VC groups must stay consistent where the hardware layout is repeated. A copy/paste or generator error in one numbered instance would compile but affect only that client or VC.
- Do not infer semantics from identical masks alone. Many registers reuse the same bit layout for different clients, read/write paths, or DAGB instances.
- Full-width status masks such as `0xFFFFFFFFL` are intentional for packed busy bits and should not be narrowed without hardware evidence.
- The `L` suffix and 32-bit mask width matter for C preprocessor arithmetic and read-modify-write expressions. Reformatting should preserve numeric values exactly.
- The include guard is opened here and closed after later chunks. This line range is not syntactically complete if extracted alone.
- Generated reserve macros are still part of the public macro namespace; deleting them can break token-pasting code or out-of-tree users even if in-tree references are not obvious.

## Unresolved Cross-Chunk References

- `DAGB1_RD_CNTL_MISC` starts at line 2360 and continues past this chunk. Lines 2369-2372 define `IO_EA_CREDIT_MASK`, `STOR_CC_LEGACY_MODE_MASK`, `EA_CC_LEGACY_MODE_MASK`, and `UTCL2_CID_MASK`.
- Later chunks contain `DAGB1_RD_TLB_CREDIT`, `DAGB1_RDCLI_*_PENDING`, the `DAGB1` write-side blocks, additional DAGB instances, and the closing `#endif`.
- Absolute register addresses and base indexes are unresolved here and must be taken from `mmhub_9_3_0_offset.h` and the SOC15 register access layer.
- Runtime behavior is unresolved in this chunk because the C code that programs MMHUB/DAGB registers is outside this header.
- The authoritative generation source for MMHUB 9.3.0 field layouts is not visible, so the reason for ASIC-specific differences from neighboring MMHUB headers remains external.
