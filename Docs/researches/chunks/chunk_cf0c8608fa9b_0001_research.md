# Chunk Research: chunk_cf0c8608fa9b_0001

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_sh_mask.h`
Line range: 1-2368

## Scope

This chunk is the beginning of the generated AMDGPU MMHUB 9.4.1 shift/mask header. It opens the include guard `_mmhub_9_4_1_SH_MASK_HEADER`, then defines preprocessor constants for MMHUB DAGB register bitfields. The covered address blocks are:

- `mmhub_dagb_dagbdec0`, fully covered in this chunk.
- `mmhub_dagb_dagbdec1`, partially covered through the first three `DAGB1_RD_CNTL_MISC` shift definitions.

The file exposes no C functions, structs, enums, or executable code in this range. Its API is a large macro namespace consumed by register programming code elsewhere in the AMD GPU driver.

## API Surface

The public interface in this chunk is made of `#define` constants with two naming forms:

- `<REGISTER>__<FIELD>__SHIFT`: bit position for a hardware register field.
- `<REGISTER>__<FIELD>_MASK`: bit mask for the same field.

Major macro families in the `DAGB0` block:

- Read client controls `DAGB0_RDCLI0` through `DAGB0_RDCLI15`: repeated fields for `VIRT_CHAN`, `CHECK_TLB_CREDIT`, `URG_HIGH`, `URG_LOW`, `MAX_BW_ENABLE`, `MAX_BW`, `MIN_BW_ENABLE`, `MIN_BW`, `OSD_LIMITER_ENABLE`, and `MAX_OSD`.
- Read global/config registers: `DAGB0_RD_CNTL`, `DAGB0_RD_GMI_CNTL`, `DAGB0_RD_ADDR_DAGB`, output max-burst and lazy-timer registers, CGTT clock-control registers, address-side client burst/timer registers, VC controls, miscellaneous credit controls, TLB credits, and pending/busy status registers.
- Write client controls `DAGB0_WRCLI0` through `DAGB0_WRCLI15`, mirroring the read client control field layout.
- Write global/config registers: `DAGB0_WR_CNTL`, `DAGB0_WR_GMI_CNTL`, `DAGB0_WR_ADDR_DAGB`, write output max-burst/lazy-timer, write CGTT clock-control, write address/data DAGB burst/timer controls, write VC controls, write miscellaneous credit controls, data/misc credits, pending/busy status registers, GPU snoop override/value, delay controls, FIFO/credit status, and performance counter definitions.
- Reserved registers `DAGB0_RESERVE0` through `DAGB0_RESERVE13`, each exposing a full-width `RESERVE` field.

The `DAGB1` block begins at line 1706 and repeats the read-side `DAGB0` layout for another DAGB decoder instance. This chunk covers `DAGB1_RDCLI0` through `DAGB1_RDCLI15`, read global/config registers, read output burst/timer registers, CGTT controls, address client burst/timer registers, and VC0-VC7 controls before stopping inside `DAGB1_RD_CNTL_MISC`.

## Control Flow

There is no runtime control flow. The only compile-time flow is the include guard:

- Lines 21-22 open `_mmhub_9_4_1_SH_MASK_HEADER`.
- The matching `#endif` is outside this chunk because the full file is much larger.

All other content is unconditional macro definition. Including this header makes every macro in the range available to downstream code.

## State Modeled

These constants model hardware register state, not software-owned state. The bitfields describe:

- DAGB read/write client routing and throttling: virtual channel selection, TLB credit checking, urgency thresholds, bandwidth enable/value fields, and OSD limiting.
- Per-VC and per-client flow-control limits: storage credits, EA credits, max burst, lazy timer, max/min bandwidth, and outstanding request limits.
- Clock-gating and light-sleep overrides: `ON_DELAY`, `OFF_HYSTERESIS`, `SOFT_STALL_OVERRIDE`, and `LS_OVERRIDE*` fields for RD/WR, L1TLB, and ATCVM clock-control registers.
- Pending and busy status: full-width `BUSY` masks on ask/go/global-send/TLB/OARB/OSD pending registers.
- Write-side coherency/snoop controls: `DAGB0_WRCLI_GPU_SNOOP_OVERRIDE` and `_VALUE`.
- Performance counter programming and results: `DAGB0_PERFCOUNTER_LO`, `DAGB0_PERFCOUNTER_HI`, `DAGB0_PERFCOUNTER{0,1,2}_CFG`, and `DAGB0_PERFCOUNTER_RSLT_CNTL`.

The repeated field layouts imply indexed hardware clients, virtual channels, TLB slots, and DAGB decoder instances, but this header does not define the register addresses or the code that writes these fields.

## Dependencies

Direct dependencies in this chunk are minimal:

- The macros depend only on the C preprocessor and integer constant syntax.
- Numeric constants use `L` suffixes for masks, so consuming code should treat them as long integer constants before any narrowing to register-width types.
- Actual register addresses are expected from companion headers, commonly AMD generated offset headers for the same IP block, not from this chunk.
- Downstream AMDGPU code likely combines these masks/shifts with register access helpers, read-modify-write macros, or generated `REG_SET_FIELD`-style helpers.

No local includes appear in the covered range.

## Risks

- The file is generated-style data. Manual edits risk introducing subtle mask/shift mismatches that compile cleanly but program incorrect hardware bits.
- Repeated register families are nearly identical. Copy/paste or generation errors are hard to spot by review because `DAGB0`, `DAGB1`, read, write, client, VC, address, and data variants differ mostly by macro prefix.
- This chunk starts the include guard but does not close it; any consumer analysis must account for later chunks to verify the full header structure.
- The line range ends in the middle of the `DAGB1_RD_CNTL_MISC` register definition, so this chunk alone presents an incomplete API for that register.
- Full-width masks such as `0xFFFFFFFFL` may be signed on platforms where `long` is 32-bit. Kernel code normally handles this pattern, but tooling or external parsers should preserve C integer semantics.

## Unresolved Cross-Chunk References

- `DAGB1_RD_CNTL_MISC` continues after line 2368. This chunk only includes `STOR_POOL_CREDIT__SHIFT`, `EA_POOL_CREDIT__SHIFT`, and `IO_EA_CREDIT__SHIFT`; the remaining shift definitions and all masks for this register are in the next chunk.
- The remainder of `mmhub_dagb_dagbdec1`, additional MMHUB address blocks, and the closing include guard are outside this chunk.
- Register address macros for the names defined here are not visible in this header chunk and must be resolved from companion generated MMHUB register offset headers or downstream users.
- Semantic meaning of field values, reset defaults, valid ranges beyond mask widths, and sequencing requirements for programming these registers are not encoded here; those details must come from hardware documentation or driver call sites.
