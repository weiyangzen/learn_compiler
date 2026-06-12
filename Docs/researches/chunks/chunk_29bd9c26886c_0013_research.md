# Chunk Research: chunk_29bd9c26886c_0013

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_sh_mask.h`  
Line range: 28456-30835

## Scope

This chunk is a generated AMD MMHUB ASIC register shift/mask header segment. It exports C preprocessor constants for bit positions and masks only; there are no functions, types, runtime branches, or storage definitions. The visible area covers the tail of the `DAGB5` write-side register field definitions, the complete `addressBlock: mmhub_dagb_dagbdec6` field-map section, and the beginning of `addressBlock: mmhub_dagb_dagbdec7`.

## API Surface

The exported API is a large set of `#define` names following:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Consumers can use these constants with MMIO register addresses from companion `*_d.h`/offset headers or register accessor helpers elsewhere in the AMDGPU driver. This chunk does not define register addresses, enum values, accessor functions, or symbolic field encoders.

Visible register families include:

- `DAGB5_WR_ADDR_DAGB_MAX_BURST1` tail fields for clients 10-15, continuing a register started before this chunk.
- `DAGB5_WR_ADDR_DAGB_LAZY_TIMER1`, `DAGB5_WR_DATA_DAGB`, `DAGB5_WR_DATA_DAGB_MAX_BURST0/1`, and `DAGB5_WR_DATA_DAGB_LAZY_TIMER0/1`.
- `DAGB5_WR_VC0_CNTL` through `DAGB5_WR_VC7_CNTL` virtual-channel credit and bandwidth fields.
- `DAGB5_WR_CNTL_MISC`, `DAGB5_WR_TLB_CREDIT`, `DAGB5_WR_DATA_CREDIT`, `DAGB5_WR_MISC_CREDIT`, write-client pending status registers, DBUS pending status, GPU snoop override registers, delay/misc control, FIFO/credit fullness status, performance counter registers, and reserve registers.
- Full `DAGB6` read-side and write-side maps: `RDCLI0-15`, `WRCLI0-15`, `RD_CNTL`, `WR_CNTL`, `RD_GMI_CNTL`, `WR_GMI_CNTL`, address/data DAGB controls, output max-burst/lazy-timer tables, CGTT clock controls for RD/WR, L1TLB, and ATCVM paths, VC0-VC7 controls, credit controls, pending status, snoop override, perf counters, and reserve registers.
- Start of `DAGB7_RDCLI0-10`; `DAGB7_RDCLI10` is incomplete in this chunk and continues in the next chunk.

## Field Patterns

Repeated read/write client registers (`DAGB6_RDCLI*`, `DAGB6_WRCLI*`, and visible `DAGB7_RDCLI*`) expose the same field layout:

- `VIRT_CHAN` at bits 0-2.
- `CHECK_TLB_CREDIT` at bit 3.
- `URG_HIGH` at bits 4-7.
- `URG_LOW` at bits 8-11.
- `MAX_BW_ENABLE` at bit 12 and `MAX_BW` at bits 13-20.
- `MIN_BW_ENABLE` at bit 21 and `MIN_BW` at bits 22-24.
- `OSD_LIMITER_ENABLE` at bit 25 and `MAX_OSD` at bits 26-31.

Repeated VC control registers (`*_RD_VC[0-7]_CNTL`, `*_WR_VC[0-7]_CNTL`, and `DAGB5_WR_VC[0-7]_CNTL`) expose:

- `STOR_CREDIT` bits 0-4.
- `EA_CREDIT` bits 5-10.
- `MAX_BW_ENABLE` bit 11 and `MAX_BW` bits 12-19.
- `MIN_BW_ENABLE` bit 20 and `MIN_BW` bits 21-23.
- `OSD_LIMITER_ENABLE` bit 24 and `MAX_OSD` bits 25-31.

Repeated per-client max-burst and lazy-timer tables pack eight 4-bit fields into a 32-bit register. `*_MAX_BURST0`/`*_LAZY_TIMER0` cover clients 0-7, while `*_MAX_BURST1`/`*_LAZY_TIMER1` cover clients 8-15. Repeated output tables pack `VC0-VC7` into the same eight-nibble layout.

Clock-gating/timing controls for `DAGB6_RD_CGTT_CLK_CTRL`, `DAGB6_L1TLB_RD_CGTT_CLK_CTRL`, `DAGB6_ATCVM_RD_CGTT_CLK_CTRL`, and write-side equivalents use the same field map: `ON_DELAY`, `OFF_HYSTERESIS`, `SOFT_STALL_OVERRIDE`, and the `LS_OVERRIDE*` bits in the upper nibble.

## Control Flow

There is no executable control flow. The only ordering is declaration order, which mirrors hardware register-block order:

1. Finish `DAGB5` write-side fields from the previous chunk.
2. Emit full `DAGB6` read client, read DAGB, read VC, and read status/control definitions.
3. Emit full `DAGB6` write client, write DAGB, write data/VC, and write status/control definitions.
4. Emit full `DAGB6` misc, FIFO, perf counter, and reserve definitions.
5. Begin `DAGB7` read-client definitions.

Driver control flow using these constants is external to this header. Typical consumers will compose register values by masking and shifting, or decode readback values for status/performance diagnostics.

## State Model

The macros describe hardware register state but hold no software state themselves.

Important state categories visible in this chunk:

- Arbitration and bandwidth state: per-client `VIRT_CHAN`, urgency, max/min bandwidth, OSD limiter, VC remap, bandwidth windows, and shared-VC count.
- Credit state: storage/EA pool credits, TLB credits, data credits, atomic credits, OSD credits, and read-return FIFO credits.
- Pipeline status: `*_PENDING` registers expose 32-bit `BUSY` bitmaps for client stages such as ASK, GO, GBLSEND, TLB, OARB, OSD, and DBUS.
- Clock/power behavior: CGTT clock-control fields and `CNTL_MISC2` disable flags affect clock gating, busy reporting, urgent boost/halt, swap control, and read-return FIFO perf/dlock settings.
- Diagnostics: FIFO empty/full fields, write/read credit-full masks, `PERFCOUNTER_LO/HI`, three perf counter config registers, and result-control trigger/clear/saturation fields.
- Reserved state: `DAGB5_RESERVE0-13` and `DAGB6_RESERVE0-13` reserve full 32-bit fields; writes should be treated as hardware-version-sensitive.

## Dependencies

This chunk depends on the surrounding generated register header contract:

- Companion register offset/address definitions must provide the actual MMIO register addresses for these field names.
- AMDGPU MMHUB initialization, clock-gating, performance-monitoring, debug, and register access code is expected to consume these masks and shifts.
- The field naming must remain synchronized with the underlying ASIC register specification for MMHUB 9.4.1.
- The chunk is structurally dependent on adjacent chunks because several register families are split by line-range boundaries.

## Risks

- Boundary truncation risk: `DAGB5_WR_ADDR_DAGB_MAX_BURST1` starts before this chunk, so this chunk lacks the comment and client 8-9 shifts. `DAGB7_RDCLI10` starts at the end and only has two shift defines here.
- Generated-header consistency risk: a wrong mask or shift silently corrupts MMIO programming. The repeated layouts make copy/paste or generator bugs hard to detect by visual inspection.
- Register-width risk: masks use 32-bit-style `...L` constants, including high-bit masks such as `0xFC000000L` and `0x80000000L`; consumers must avoid signed-width assumptions when combining or comparing values.
- Reserved-register risk: reserve masks expose full-width writable-looking constants, but hardware may require preserving reset values or avoiding writes.
- Semantic coupling risk: field names such as `DISABLE_*_CG`, `SOFT_STALL_OVERRIDE`, `LS_OVERRIDE*`, `URG_HALT_ENABLE`, and snoop override bits can affect power, clocking, coherency, or progress if programmed incorrectly.
- Repetition risk: `DAGB6` read/write blocks are nearly symmetric, but not interchangeable. Callers must use read-side macros with read-side registers and write-side macros with write-side registers.

## Unresolved Cross-Chunk References

- Previous chunk `chunk_9f549dbd0903_0012` should contain the start of `DAGB5_WR_ADDR_DAGB_MAX_BURST1` and earlier `DAGB5` read/write context.
- Next chunk `chunk_c4baf2ff3004_0014` should contain the rest of `DAGB7_RDCLI10`, subsequent `DAGB7_RDCLI*` entries, and the rest of the `mmhub_dagb_dagbdec7` block.
- The actual register addresses are outside this chunk and likely in the matching `mmhub_9_4_1_d.h` or equivalent generated offset header.
- Runtime code that programs these fields is outside this header, so safe values, reset defaults, and sequencing requirements cannot be established from this chunk alone.
