# Chunk Research: chunk_4967f073a833_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_2_3_0_sh_mask.h`
Line range: 2341-4721

## Scope

This chunk is a data-only slice of the generated AMD MMHUB 2.3 register shift/mask header. It defines bit positions and already-shifted masks for the tail of the `mmhub_dagbdec` address block and the beginning of `mmhub_mmea_mmeadec0`.

The requested range contains no functions, structs, enums, inline helpers, executable statements, include directives, register offsets, defaults, or include-guard boundaries. It contains 2,167 visible `#define` lines: 1,082 `__SHIFT` macros and 1,085 `_MASK` macros. The count mismatch is caused by chunk boundaries: this range starts in the middle of `DAGB0_WR_TLB_CREDIT` and ends immediately after the first `MMEA0_PERFCOUNTER_LO` shift macro.

## APIs And Data Defined

- The exposed API is a macro set named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- `__SHIFT` macros encode the bit offset for a field in a 32-bit MMHUB register.
- `_MASK` macros encode the field mask in final register position, usually with an `L` suffix.
- The visible register prefixes are `DAGB0_*` and `MMEA0_*`.
- There are 244 `DAGB0_*` macro definitions and 1,923 `MMEA0_*` macro definitions in this range.

Major visible register groups:

- `DAGB0_WR_TLB_CREDIT` tail and write-side credit controls: data credits, miscellaneous write credits, OSD credits, data FIFO credits, and atomic FIFO credits.
- `DAGB0_WRCLI_*` pending/status and snoop override controls: ASK/GO/global-send/TLB/OARB/OSD/DBUS busy masks plus GPU snoop override and override-value masks.
- `DAGB0_DAGB_DLY`, `DAGB0_CNTL_MISC`, and `DAGB0_CNTL_MISC2`: DAGB delay/client/position fields, EA virtual-channel remaps, bandwidth timing fields, urgency controls, clock-gating disable flags, parity enable, swap control, and read-return FIFO credit fields.
- `DAGB0_FIFO_EMPTY`, `DAGB0_FIFO_FULL`, `DAGB0_WR_CREDITS_FULL`, and `DAGB0_RD_CREDITS_FULL`: full-register busy/full status masks.
- `DAGB0_PERFCOUNTER_*`: low/high counter fields, three performance counter configuration registers, and result-control fields for counter enable, clear, select, mode, and compare handling.
- `DAGB0_RESERVE0` through `DAGB0_RESERVE9`: full-register reserved-field masks.
- `MMEA0_DRAM_*` client/group, group-to-VC, lazy, CAM, page-burst, priority-age, priority-queueing, fixed-priority, urgency, and quantum registers for DRAM read/write arbitration.
- `MMEA0_ADDRNORM*` and `MMEA0_ADDRDEC*`: normalized base/limit/offset address fields, hole and non-power-of-two channel configuration, bank and misc decode controls, address hash selection, harvest controls, base/mask/config/select/column/rank-map fields for address decoders 0 and 1, secondary chip-select variants, global controls, GECC harvest adjustments, and masking.
- `MMEA0_IO_*`: IO read/write client-to-group maps, combine-flush thresholds, group burst controls, priority-age/queueing/fixed/urgency controls, large urgency masking tables, and quantum registers.
- `MMEA0_SDP_*`: SDP arbitration controls for DRAM/final arbiters, DRAM and IO priority nibbles, tag/response credits, tag reserves, virtual-channel credit reserves, and request-control overrides.
- `MMEA0_MISC` and `MMEA0_LATENCY_SAMPLING`: relative arbitration priority flags, early write-return enables, link-manager timing controls, command-stream favoritism and switching controls, and sampler filters for DRAM/GMI/IO, read/write/atomic classes, and VC selection.
- `MMEA0_PERFCOUNTER_LO`: only `COUNTER_LO__SHIFT` appears in this chunk; the matching mask and subsequent MMEA0 performance counter definitions continue after the requested range.

## Control Flow

There is no direct runtime control flow in this header slice. It contributes compile-time constants consumed by AMDGPU MMHUB and display code through register helper macros.

The usual consuming flow is:

1. A MMHUB 2.3 consumer includes `mmhub_2_3_0_offset.h`, `mmhub_2_3_0_sh_mask.h`, and often `mmhub_2_3_0_default.h`.
2. Runtime code uses register helpers such as `RREG32_SOC15`, `WREG32_SOC15`, `REG_SET_FIELD`, `REG_GET_FIELD`, and related SOC15 macros.
3. The offset header supplies register addresses such as `mmDAGB0_CNTL_MISC2`; this chunk supplies the field masks and shifts for those register names.
4. The helper macros paste register and field tokens into exact `*_MASK` and `*__SHIFT` identifiers, then generate read/modify/write values or decode register fields.

The visible constants affect control flow indirectly. For example, `mmhub_v2_3_update_medium_grain_clock_gating()` sets or clears `DAGB0_CNTL_MISC2__DISABLE_*_CG_MASK` bits, and `mmhub_v2_3_get_clockgating()` branches on the same masks when reporting `AMD_CG_SUPPORT_MC_MGCG`.

## State And Data Effects

- The chunk defines no mutable software state and performs no reads or writes by itself.
- Its constants describe hardware-visible MMHUB state for DAGB and MMEA address decode/arbitration blocks.
- Consumer writes can alter MMHUB write credits, OSD and FIFO credit partitioning, snoop override state, DAGB virtual-channel remapping, bandwidth timing, urgency and clock-gating controls, MMEA address normalization/decode, DRAM/IO group mapping, VC mapping, arbitration policy, SDP credits, and latency sampler selection.
- Consumer reads can observe pending/busy vectors, FIFO empty/full state, credit-full status, performance counter values, DRAM/IO/MMEA arbitration state encoded in status-like fields, and sampler/performance-counter outputs.
- Many fields are packed nibbles, bytes, or fixed-width repeated lanes. Others are full-register masks such as `0xFFFFFFFFL`, and high-bit flags use masks such as `0x80000000L`.
- Masks are pre-shifted. Callers using these macros must not treat `_MASK` values as unshifted widths.

## Dependencies

- Direct include consumers found in this tree are:
  - `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v2_3.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn31/dcn31_resource.c`
- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_2_3_0_offset.h`. It supplies `mmDAGB0_*` and `mmMMEA0_*` register offsets for the field names in this chunk.
- The matching default-value header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_2_3_0_default.h`; consumers may combine defaults with these field masks during initialization.
- Register helper conventions are required: `REG_SET_FIELD`, `REG_GET_FIELD`, `SOC15_REG_ENTRY`, `RREG32_SOC15`, and `WREG32_SOC15` rely on exact macro spelling and the split between offset, default, and shift/mask headers.
- The semantics depend on MMHUB hardware blocks, especially DAGB credit/clock-gating paths and MMEA DRAM/IO/GMI address decode, arbitration, SDP, and performance-monitoring paths.
- Neighboring generated MMHUB headers for other ASIC generations contain similar names, but this file is the MMHUB 2.3 contract used by the Vangogh/Yellow Carp-era code paths represented by `mmhub_v2_3.c` and `dcn31_resource.c`.

## Risks And Invariants

- Generated-register fidelity is the primary invariant. A wrong bit shift or mask silently misprograms MMIO while still compiling.
- Macro spelling is part of the API. Register name, field name, double-underscore separators, and suffixes must remain exact for token-pasting helper macros.
- Shift and mask pairs must agree. A shift at bit `0x1f` must pair with `0x80000000L`; packed fields must occupy exactly the documented width.
- Repeated fields must stay structurally consistent across read/write, DRAM/IO, decoder 0/decoder 1, chip-select pairs, and VC lanes. Copying a `RD` field into a `WR` block, or decoder 0 into decoder 1, can target the wrong hardware behavior.
- Clock-gating masks in `DAGB0_CNTL_MISC2` are actively used by `mmhub_v2_3.c`; mistakes there can invert power-management behavior or report wrong clock-gating capability.
- Address decode and normalization fields are high risk because they define physical memory/channel/chip-select mapping. Bad values can route memory traffic incorrectly or break harvested-channel layouts.
- Arbitration, priority, credit, and latency-sampling fields are performance-sensitive. Numeric mistakes may look like QoS, starvation, timeout, or bandwidth regressions rather than obvious build failures.
- This header does not encode access type, reset value, write-one-to-clear behavior, legal enum values, or sequencing requirements. Those must come from hardware documentation, defaults, or runtime code.
- Manual edits are high risk unless regenerated from the authoritative register database and checked against the matching offset/default headers.

## Unresolved Cross-Chunk References

- Lines before 2341 contain the start of `DAGB0_WR_TLB_CREDIT`, including its register comment and the `TLB0` through `TLB3` shift definitions. This chunk begins at `TLB4__SHIFT`, so the full register block spans the previous chunk and this one.
- Lines before this range also contain the include guard, license, top-level `mmhub_dagbdec` start, DAGB read-side clients, read-side credits, write clients, and `DAGB0_WR_CNTL_MISC`.
- Lines after 4721 contain the `MMEA0_PERFCOUNTER_LO__COUNTER_LO_MASK` definition plus `MMEA0_PERFCOUNTER_HI`, `MMEA0_PERFCOUNTER*_CFG`, later MMEA0 error/EDC/DSM/clock-control registers, the rest of the file, and the closing include guard.
- The `mmhub_mmea_mmeadec0` address block starts inside this chunk at line 2627; its later registers continue in following chunks.
- Absolute register offsets and base indices are outside this chunk in `mmhub_2_3_0_offset.h`.
- Runtime policies for when to program DAGB credits, MMEA address decode, arbitration, and SDP fields live in AMDGPU/DC source files, not in this generated shift/mask slice.
