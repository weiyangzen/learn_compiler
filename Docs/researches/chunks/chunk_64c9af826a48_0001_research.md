# Chunk Research: chunk_64c9af826a48_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_0_sh_mask.h`
Line range: 1-2368

## Scope

This chunk is the opening slice of the generated AMD MMHUB 1.0 shift/mask header. It contains the copyright/license block, the start of the include guard, the `mmhub_dagbdec` address-block marker, and 2,179 C preprocessor `#define` entries. There are no functions, structs, enums, executable statements, or data objects.

The macro API follows the standard generated AMD register-header convention: `REGISTER__FIELD__SHIFT` gives a field's low bit, and `REGISTER__FIELD_MASK` gives the bit mask. Consumers combine these field constants with matching register address macros from `mmhub_1_0_offset.h` and AMDGPU register helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, `RREG32`, and `WREG32`.

## APIs And Data Defined

The visible API describes MMHUB DAGBDEC register fields for `DAGB0` and the beginning of `DAGB1`:

- `DAGB0_RDCLI0` through `DAGB0_RDCLI15`: per-read-client routing and arbitration fields for `VIRT_CHAN`, `CHECK_TLB_CREDIT`, urgent high/low thresholds, max/min bandwidth controls, OSD limiter enable, and max OSD count.
- `DAGB0_RD_*` common control registers: read-side SCLK/window/IO-level controls, GMI credits and burst/timer values, read address DAGB enable/jump-ahead/self-init/whoami fields, output per-VC burst and lazy timer fields, clock-gating test/override controls, per-client address burst and lazy timer tables, per-VC credit/bandwidth/OSD controls, miscellaneous credit and UTCL2 client ID fields, TLB credits, and read-client pending status masks.
- `DAGB0_WRCLI0` through `DAGB0_WRCLI15`: write-client equivalents of the read-client routing and arbitration fields.
- `DAGB0_WR_*` common control registers: write-side SCLK/window/IO-level controls, GMI controls, write address/data DAGB enable and per-client burst/timer tables, per-VC credit/bandwidth/OSD controls, miscellaneous write credits, TLB credits, write data and atomic/OSD credits, and write-client pending status masks including DBUS ask/go pending.
- `DAGB0_DAGB_DLY`, `DAGB0_CNTL_MISC`, and `DAGB0_CNTL_MISC2`: delay injection/select fields, EA VC remapping, bandwidth initialization/gap timing, urgent boost/halt controls, clock-gating disable bits, EA request busy-disable bits, and swap control.
- `DAGB0_FIFO_EMPTY`, `DAGB0_FIFO_FULL`, `DAGB0_WR_CREDITS_FULL`, and `DAGB0_RD_CREDITS_FULL`: packed status masks for FIFO and credit fullness/emptiness.
- `DAGB0_PERFCOUNTER_LO`, `DAGB0_PERFCOUNTER_HI`, `DAGB0_PERFCOUNTER0_CFG` through `DAGB0_PERFCOUNTER2_CFG`, and `DAGB0_PERFCOUNTER_RSLT_CNTL`: performance counter value, compare, selection, mode, enable, clear, trigger, and saturation-control fields.
- `DAGB0_RESERVE0` through `DAGB0_RESERVE17`: full-register reserve field masks.
- `DAGB1_RDCLI0` through `DAGB1_RDCLI15` and read-side common fields through the start of `DAGB1_RD_CNTL_MISC`: a second DAGB instance mirroring the `DAGB0` read-side layout for client controls, read common controls, address DAGB controls, clock-gating controls, per-client burst/timer tables, and `RD_VC0_CNTL` through `RD_VC7_CNTL`.

Many groups are intentionally regular. The read and write client macros use the same bit layout across clients 0-15. Per-VC tables pack eight 4-bit entries into one 32-bit register. Per-client burst/timer tables are split into `CLIENT0`-`CLIENT7` and `CLIENT8`-`CLIENT15` registers. Per-TLB credit registers pack six 5-bit TLB credit fields.

## Control Flow

There is no runtime control flow in this chunk. The constants affect driver control flow only indirectly when implementation files assemble, mask, compare, or decode hardware register values.

Typical use is:

1. A MMHUB 1.0 consumer includes `mmhub_1_0_offset.h` for register addresses and this header for field positions and masks.
2. The consumer builds or reads a 32-bit register value with field helpers or direct bit operations.
3. The resulting value is written to or read from the MMHUB hardware register through AMDGPU MMIO accessors.

The fields in this chunk mostly support DAGB arbitration, virtual-channel mapping, credit accounting, clock-gating controls, pending-state polling, and performance counter programming. The pending and FIFO/credit status registers are read-oriented API surfaces; the credit, bandwidth, limiter, remap, and clock-gating fields are write-oriented programming surfaces.

## State And Data Effects

The header itself has no mutable state and performs no I/O. It describes hardware state that can be changed or observed by MMHUB consumers:

- Client and VC state: client-to-virtual-channel selection, urgent thresholding, max/min bandwidth windows, OSD limiting, and max OSD counts.
- Credit state: storage, EA, IO EA, TLB, write data, atomic, DLOCK, and OSD credit fields used to size or observe MMHUB flow-control pools.
- DAGB routing state: address/data DAGB enable bits, jump-ahead controls, self-init disable, `WHOAMI`, and packed per-client burst/timer settings.
- Clock/power state: clock-gating delay/hysteresis fields, soft-stall override, light-sleep override bits, and `DAGB0_CNTL_MISC2` clock-gating disable bits.
- Status/diagnostic state: pending-client masks, FIFO empty/full masks, credit-full masks, reserve registers, and performance counter selection/result controls.

Because the constants are compile-time metadata, local memory safety is not a concern. The primary effect of a bad constant is silent MMIO misprogramming: consumers may set, clear, preserve, poll, or decode the wrong hardware bits.

## Dependencies

- Direct MMHUB 1.0 include consumers in this tree include `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v1_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/uvd_v7_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/vce_v4_0.c`, and `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dce120/dce120_resource.c`.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/gmc_v9_0.c` includes the matching MMHUB 1.0 offset header and participates in the same generation's memory-controller/MMHUB programming surface, though it does not include this shift/mask header in the observed include list.
- The matching register-address data is outside this chunk in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_0_offset.h`. Default reset values are in `mmhub_1_0_default.h`.
- The field macro names are part of the generated AMDGPU register API. Token-pasting helpers depend on exact `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` spellings.
- Similar DAGBDEC layouts appear in other MMHUB generation headers such as `mmhub_2_0_0_sh_mask.h`, but those are not substitutes for MMHUB 1.0 values.

## Risks And Invariants

- Numeric fidelity is the central invariant. A one-bit shift or mask error can re-route clients, corrupt credit sizing, disable the wrong clock-gating path, or break polling of pending/full/empty status.
- Macro spelling and instance numbering are API. Renaming `DAGB0_RDCLI13__MAX_OSD_MASK`, changing `RDCLI`/`WRCLI` indices, or swapping `DAGB0` and `DAGB1` prefixes can break token-pasted consumers or compile while programming the wrong instance.
- Repeated blocks must remain structurally aligned. Client 0-15, VC 0-7, TLB 0-5, reserve 0-17, and perf counter 0-2 groups are copy-patterned; a single divergent field in one instance may be hard to notice in review.
- Several masks intentionally cover all 32 bits, including pending `BUSY`, reserve, and counter-low fields. Consumers must not assume every macro describes a narrow field.
- Some names have hardware-specific semantics that are not explained in this header (`OSD`, `EA`, `DLOCK`, `UTCL2_CID`, `DAGB`, `GMI`, `CGTT`). Correct behavior depends on the hardware register database and surrounding driver code, not this file alone.
- The chunk ends mid-register group at `DAGB1_RD_CNTL_MISC`; completeness checks for that group must include the next chunk before treating the register description as complete.

## Unresolved Cross-Chunk References

- Lines after 2368 complete `DAGB1_RD_CNTL_MISC` by adding the remaining masks for `IO_EA_CREDIT`, `STOR_CC_LEGACY_MODE`, `EA_CC_LEGACY_MODE`, and `UTCL2_CID`.
- Later chunks are expected to continue `DAGB1` read-side status fields, `DAGB1` write-side client/control fields, later MMHUB register blocks, and the closing `#endif` for `_mmhub_1_0_SH_MASK_HEADER`.
- The source chunk starts the include guard but does not close it within lines 1-2368.
- Register offsets, base indices, and reset defaults are not derivable from this chunk; they must be resolved from `mmhub_1_0_offset.h` and `mmhub_1_0_default.h`.
- The visible macros do not identify which DAGB clients correspond to display, UVD, VCE, graphics, or other engines. That mapping is outside this shift/mask header and must be inferred from MMHUB programming code or the AMD register database.
