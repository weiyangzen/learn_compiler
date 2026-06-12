# Chunk Research: chunk_e79e0e7fbfc9_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_7_sh_mask.h`
Line range: 1-2365

## Scope

This chunk is the opening slice of the generated MMHUB 1.7 shift/mask header. It starts with the AMD MIT-style license, opens the `_mmhub_1_7_SH_MASK_HEADER` include guard, and defines C preprocessor constants for register bitfield shifts and masks.

The visible content is data-only preprocessor API. It contains no structs, enums, functions, inline helpers, or executable statements. The chunk covers all of address block `mmhub_dagb_dagbdec0` and the beginning of `mmhub_dagb_dagbdec1`. The requested range ends inside the `DAGB1_RD_VC2_CNTL` field group, so the file and the current register group continue in later chunks.

## APIs And Data Defined

- The exported API is a large set of `#define` constants named like `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- The chunk contains 2,178 visible `#define` lines, including the include guard macro. Most register fields appear as pairs: one shift constant and one bit mask constant.
- The register namespace is DAGB-centric. `DAGB0_*` covers the complete first DAGB decoder block, and `DAGB1_*` begins the second decoder block.
- Field masks are 32-bit register masks with an `L` suffix, for example `DAGB0_RDCLI0__VIRT_CHAN_MASK 0x00000007L`, `DAGB0_CNTL_MISC2__DISABLE_RDREQ_CG_MASK 0x00000010L`, and `DAGB0_PERFCOUNTER_LO__COUNTER_LO_MASK 0xFFFFFFFFL`.
- Shift constants are hexadecimal bit positions, for example `DAGB0_RDCLI0__MAX_OSD__SHIFT 0x1a` and `DAGB0_RD_CNTL__FIX_JUMP__SHIFT 0x1a`.

Major visible register families include:

- `DAGB0_RDCLI0` through `DAGB0_RDCLI15`: read-client arbitration fields for virtual channel selection, TLB-credit checking, high/low urgency thresholds, max/min bandwidth limiters, OSD limiter enable, and max outstanding depth.
- `DAGB0_RD_*` control groups: read-side global DAGB control, GMI control, address DAGB control, output DAGB max burst/lazy timer by VC, clock-gating controls for RD/L1TLB/ATCVM, per-client address DAGB max burst/lazy timers, VC0-VC7 credit/bandwidth/OSD controls, TLB credit, return credit, pending status, and miscellaneous read controls.
- `DAGB0_WRCLI0` through `DAGB0_WRCLI15`: write-client arbitration fields with the same virtual channel, TLB credit, urgency, bandwidth, and OSD-limit shape as the read clients.
- `DAGB0_WR_*` control groups: write-side global control, GMI control, address/data DAGB controls, output DAGB timers, clock-gating controls for WR/L1TLB/ATCVM, per-client max burst/lazy timers, VC0-VC7 write credits, data/misc/OSD/atomic FIFO credits, GPU snoop override bitmaps, pending status, and DBUS pending status.
- `DAGB0_CNTL_MISC` and `DAGB0_CNTL_MISC2`: VC remapping, bandwidth initialization/gap timing, urgency boost/halt, clock-gating disable bits, EA busy-disable bits, swap control, RDRET FIFO controls, and HDP CID fields.
- Error, FIFO, and performance-monitor groups: `DAGB0_FATAL_ERROR_*`, `DAGB0_FIFO_EMPTY`, `DAGB0_FIFO_FULL`, `DAGB0_WR_CREDITS_FULL`, `DAGB0_RD_CREDITS_FULL`, `DAGB0_PERFCOUNTER_*`, and `DAGB0_L1TLB_REG_RW`.
- Reserve groups: `DAGB0_RESERVE1` through `DAGB0_RESERVE4`, each exposing a full-register `RESERVE` field.
- `DAGB1_RDCLI0` through `DAGB1_RDCLI15` and early `DAGB1_RD_*` groups: the second DAGB decoder's read-side definitions mirror the first decoder's read-client and early read-control layout.

## Control Flow

There is no runtime control flow in this chunk. The macros are compile-time constants used by MMIO helper macros and register-table code.

The typical consuming flow is:

1. `mmhub_v1_7.c` includes `mmhub/mmhub_1_7_offset.h` for register offsets and this `mmhub/mmhub_1_7_sh_mask.h` header for field positions.
2. Driver code reads a register with helpers such as `RREG32_SOC15()` or `RREG32_SOC15_OFFSET()`.
3. It modifies fields with `REG_SET_FIELD()`, `REG_GET_FIELD()`, direct mask operations, or bitwise checks using the `__SHIFT` and `_MASK` constants from this header.
4. It writes the resulting value back with `WREG32_SOC15()` or related helpers.

Visible examples from the consumer side include medium-grain clock-gating code that reads `regDAGB0_CNTL_MISC2` and applies `DAGB0_CNTL_MISC2__DISABLE_WRREQ_CG_MASK`, `DAGB0_CNTL_MISC2__DISABLE_WRRET_CG_MASK`, `DAGB0_CNTL_MISC2__DISABLE_RDREQ_CG_MASK`, `DAGB0_CNTL_MISC2__DISABLE_RDRET_CG_MASK`, `DAGB0_CNTL_MISC2__DISABLE_TLBWR_CG_MASK`, and `DAGB0_CNTL_MISC2__DISABLE_TLBRD_CG_MASK`. The same source also uses DAGB snoop override registers by offset, while the masks in this chunk define those registers as full 32-bit enable bitmaps.

## State And Data Effects

- This chunk has no mutable state and performs no hardware access by itself.
- Its constants define the bit layout of hardware MMIO registers. Consumers use those constants to alter MMHUB state.
- The visible DAGB state domains include read/write client scheduling, virtual-channel routing, urgency thresholds, bandwidth throttling, outstanding request limits, GMI/Ea crediting, TLB and return credits, clock-gating/low-power overrides, snoop override bitmaps, fatal-error capture, FIFO fullness/emptiness visibility, and performance counter selection/control.
- Full-register masks such as the pending `BUSY` fields and snoop override `ENABLE` fields model bitmap state. Consumers must interpret bit positions according to hardware client numbering, not according to field names in this header.
- The `DAGB0_FATAL_ERROR_STATUS*` fields expose captured error metadata: valid bit, CID, address low/high portions, tag, VFID/VF flags, address space, IO/size flags, FED, operation, snoop/invalidate/NACK/read-only/memlog/end-of-packet status.

## Dependencies

- Direct consumer: `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v1_7.c` includes this header and the matching `mmhub_1_7_offset.h`.
- Matching offset definitions live in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_7_offset.h`; those provide `regDAGB*` register offsets and base-index macros. This chunk only provides field shifts and masks.
- Register access depends on AMDGPU/SOC15 helpers and macros such as `RREG32_SOC15`, `WREG32_SOC15`, `RREG32_SOC15_OFFSET`, `WREG32_SOC15_OFFSET`, `REG_SET_FIELD`, `REG_GET_FIELD`, `SOC15_REG_OFFSET`, and `SOC15_REG_ENTRY`.
- The include path and IP naming rely on surrounding AMDGPU headers such as `amdgpu.h`, `soc15.h`, `soc15_common.h`, and `mmhub_v1_7.h`.
- Neighbor MMHUB shift/mask headers, including `mmhub_1_0_sh_mask.h`, `mmhub_1_8_0_sh_mask.h`, `mmhub_2_0_0_sh_mask.h`, and later MMHUB variants, define similar field layouts for other ASIC versions. They are useful comparison points but are separate hardware contracts.

## Risks And Invariants

- The main invariant is exact generated-register-map fidelity. A changed shift or mask can silently program the wrong field in a live hardware register.
- Shift/mask pairs must stay synchronized. If a mask no longer corresponds to its shift and field width, `REG_SET_FIELD`-style updates can corrupt neighboring fields.
- Register-prefix naming is part of the API. Token-pasting field helpers expect exact names such as `DAGB0_CNTL_MISC2__DISABLE_RDREQ_CG_MASK`; renaming a field breaks compilation even if the numeric value is unchanged.
- Many client and VC groups intentionally repeat identical bit layouts across instances. Deduplication or hand refactoring would be risky because the generated macro names are the compatibility layer.
- Full-width masks like `0xFFFFFFFFL` are intentional for bitmap/status registers. Static checks should not treat them as overbroad without register context.
- Some visible consumers operate on related `DAGB0` and `DAGB1` registers together. This chunk contains all `DAGB0_CNTL_MISC2` masks but not the later `DAGB1_CNTL_MISC2` counterpart, so chunk-local analysis cannot validate all paired clock-gating code.
- The header guard opens in this chunk and closes later in the file. This range is not a standalone compilable header.
- The line range ends mid-register group at `DAGB1_RD_VC2_CNTL`; any completeness check must allow that the remaining shift/mask definitions continue in the next chunk.

## Unresolved Cross-Chunk References

- The rest of `DAGB1_RD_VC2_CNTL` after line 2365, and later `DAGB1` read/write, miscellaneous, error, FIFO, performance, reserve, and possible additional address-block definitions, are outside this chunk.
- `DAGB1_CNTL_MISC2` is outside this chunk but is used beside `DAGB0_CNTL_MISC2` by `mmhub_v1_7.c` clock-gating code.
- The closing `#endif` for `_mmhub_1_7_SH_MASK_HEADER` is outside this chunk.
- Absolute MMIO addresses cannot be resolved from this chunk alone; they require `mmhub_1_7_offset.h` and SOC15 base-address tables.
- Hardware client meanings for bitmaps such as pending `BUSY`, snoop override `ENABLE`, FIFO flags, and credit status are not enumerated in this chunk.
- Runtime sequencing, reset constraints, and allowed values for fields such as credits, bandwidth windows, VC remaps, and performance selector values are defined by hardware documentation or consuming driver code outside this generated mask header.
