# Chunk Research: chunk_5597b418b6c7_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_8_0_sh_mask.h`
Line range: 14074-16398

## Scope And Purpose

This chunk is a middle slice of the generated AMD MMHUB 1.8.0 shift/mask header. It defines preprocessor constants for bit positions and bit masks in MMEA2 and MMEA3 MMHUB register fields. There are no C functions, structs, enums, executable statements, include directives, or mutable variables in this range.

The visible API surface is entirely macro based:

- `<REGISTER>__<FIELD>__SHIFT` gives the least-significant bit position for a field.
- `<REGISTER>__<FIELD>_MASK` gives the raw 32-bit mask for that field.
- Generated field names can legitimately produce doubled names such as `CID0_MASK_MASK`, where the hardware field is named `CID0_MASK` and the suffix denotes the mask macro.

The requested range contains 2,190 `#define` directives: 1,102 visible shift macros and 1,088 visible mask macros. The mismatch is caused by chunk boundaries: the range starts with only the last two mask macros for `MMEA2_IO_WR_PRI_URGENCY_MASKING`, and ends after only the shift macros for `MMEA3_LATENCY_SAMPLING`.

## Register Family Map

- Lines 14074-14075: tail of `MMEA2_IO_WR_PRI_URGENCY_MASKING`, with only `CID30_MASK_MASK` and `CID31_MASK_MASK` visible.
- Lines 14076-14129: `MMEA2_IO_RD_PRI_QUANT_PRI1..3` and `MMEA2_IO_WR_PRI_QUANT_PRI1..3`, each packing group 0-3 threshold fields into byte lanes.
- Lines 14130-14335: `MMEA2_SDP_*` arbitration, final arbiter, priority, credit, tag reserve, virtual-channel credit reserve, and request-control fields.
- Lines 14336-14462: `MMEA2_MISC`, `MMEA2_LATENCY_SAMPLING`, and MMEA2 performance counter low/high/config/result-control fields.
- Lines 14463-14764: MMEA2 uncorrectable/correctable error-status fields, diagnostic single-write and error-injection controls, clock-gating control, EDC mode, general error status, miscellaneous throttling/blocking controls, and always-on link-manager fields.
- Line 14765: address-block marker for `aid_mmhub_ea_mmeadec3`, starting the MMEA3 decoder block.
- Lines 14766-15154: MMEA3 DRAM read/write client-to-group maps, group-to-VC maps, lazy accumulation, CAM controls, page burst limits, and priority controls.
- Lines 15155-15673: MMEA3 GMI read/write client grouping, group-to-VC maps, lazy accumulation, CAM controls, page burst limits, priority controls, urgency masking for CIDs 0-31, and quantized priority thresholds.
- Lines 15674-16124: MMEA3 IO read/write client grouping, combine-flush timers, group burst limits, priority controls, urgency masking for CIDs 0-31, and quantized priority thresholds.
- Lines 16125-16381: MMEA3 SDP arbitration, priority, credit, reserve, request-control, and miscellaneous link/arbitration fields.
- Lines 16382-16398: start of `MMEA3_LATENCY_SAMPLING`, with sampler select shifts visible but matching masks outside the requested range.

## APIs And Data Defined

This chunk exports compile-time bitfield definitions for the MMHUB MMEA2 tail and MMEA3 body. It does not define register addresses; those live in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_8_0_offset.h`, which is included alongside this header by `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v1_8.c`.

Major visible macro groups:

- IO priority quantization: `MMEA2_IO_*_PRI_QUANT_PRI[1-3]` and `MMEA3_{DRAM,GMI,IO}_{RD,WR}_PRI_QUANT_PRI[1-3]` define four threshold byte fields, `GROUP0_THRESHOLD` through `GROUP3_THRESHOLD`.
- Client grouping: `MMEA3_{DRAM,GMI,IO}_{RD,WR}_CLI2GRP_MAP0` maps CIDs 0-15 to groups, and `*_MAP1` maps CIDs 16-31 to groups. Each CID field uses a 2-bit group encoding.
- Group-to-VC routing: `MMEA3_{DRAM,GMI}_{RD,WR}_GRP2VC_MAP` maps groups 0-3 to virtual channels.
- Lazy and combine behavior: DRAM/GMI `*_LAZY` registers expose group delay and request accumulation threshold/timeout/idle-max fields; IO `*_COMBINE_FLUSH` registers expose group timers and `COMB_MODE`.
- Arbitration and burst controls: `*_CAM_CNTL`, `*_PAGE_BURST`, `MMEA3_IO_GROUP_BURST`, `MMEA{2,3}_SDP_ARB_DRAM`, `MMEA{2,3}_SDP_ARB_GMI`, and `MMEA{2,3}_SDP_ARB_FINAL` control depth, reorder limits, refill/page chaining, read/write burst limits, read-only VC bits, and error/halt request behavior.
- Priority scoring: `*_PRI_AGE`, `*_PRI_QUEUING`, `*_PRI_FIXED`, and `*_PRI_URGENCY` define group-level aging, queueing, fixed, urgency coefficient, and urgency-mode fields for DRAM, GMI, and IO read/write arbiters.
- Urgency masking: `MMEA3_GMI_{RD,WR}_PRI_URGENCY_MASKING` and `MMEA3_IO_{RD,WR}_PRI_URGENCY_MASKING` expose one bit per CID 0-31 to mask urgency behavior.
- SDP credit and reservation: `MMEA{2,3}_SDP_CREDITS`, `*_TAG_RESERVE0/1`, `*_VCC_RESERVE0/1`, and `*_VCD_RESERVE0/1` define tag limits, read/write response credits, per-VC tag reservations, per-VC credit reservations, and `DISTRIBUTE_POOL`.
- Request controls: `MMEA{2,3}_SDP_REQ_CNTL` exposes request pass override bits for read/write/atomic, DRAM/GMI chain override bits, `INNER_DOMAIN_MODE`, and request block-level fields.
- Miscellaneous link/arbitration controls: `MMEA{2,3}_MISC` defines relative priority enable bits for DRAM/GMI/IO arbiters, early write return enables for VC0-VC7, link-manager mode/timing fields, and chip-select favor/switch behavior. `MMEA2_MISC2` adds chip-select group swap, IO read/write priority enable, request blocking status/control, and DRAM/GMI throttles.
- Performance counters: `MMEA2_PERFCOUNTER_LO`, `MMEA2_PERFCOUNTER_HI`, `MMEA2_PERFCOUNTER0_CFG`, `MMEA2_PERFCOUNTER1_CFG`, and `MMEA2_PERFCOUNTER_RSLT_CNTL` provide low/high counter storage, compare value, performance selector ranges, mode, enable/clear, trigger, and saturation controls.
- Error and diagnostics: `MMEA2_UE_ERR_STATUS_LO/HI`, `MMEA2_CE_ERR_STATUS_LO/HI`, `MMEA2_ERR_STATUS`, `MMEA2_DSM_CNTL*`, `MMEA2_EDC_MODE`, and `MMEA2_CGTT_CLK_CTRL` define RAS status fields, ECC/parity/fed/poison counters, single-write diagnostic controls, delayed error injection controls, fatal/interrupt behavior, EDC handling, and clock-gating overrides.
- Latency sampling: `MMEA2_LATENCY_SAMPLING` is complete in this chunk; `MMEA3_LATENCY_SAMPLING` starts at the end and is incomplete here.

## Control Flow

There is no runtime control flow in this header slice. The effective control flow is in consumers that combine these constants with MMIO register access helpers:

1. A consumer includes `mmhub_1_8_0_offset.h` for `reg<REGISTER>` address/base-index constants and this file for field masks and shifts.
2. Code reads, writes, or updates a 32-bit register value through SOC15/MMIO helpers.
3. Register-field helper macros paste the symbolic register and field names into `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT`.
4. The encoded value controls MMHUB hardware routing, arbitration, credit allocation, diagnostic injection, performance counters, or RAS status handling.

The chunk therefore influences execution indirectly: incorrect constants can make otherwise correct C code program the wrong bits, read the wrong status, or clear/report the wrong error condition.

## State And Data Model

The chunk stores no software state. It models hardware state as compile-time constants over 32-bit register words.

Visible hardware state includes:

- Per-CID traffic grouping for MMEA3 DRAM, GMI, and IO read/write clients.
- Per-group virtual-channel selection, queue depths, reorder limits, burst limits, lazy request accumulation, and IO combine-flush timing.
- Per-group arbitration scores and thresholds for age, queueing, fixed priority, urgency, and quantized priority tiers.
- Per-CID urgency-mask bits for GMI and IO read/write paths.
- SDP arbitration state, read-only VC flags, error/halt signaling, response credits, tag reservations, VCC/VCD credit reservations, and request override/blocking controls.
- MMEA2 RAS and diagnostic state, including correctable/uncorrectable error status, ECC/parity/fed/poison information, EDC behavior, single-write DSM irritator data, error-injection selection/delay, fatal interrupt policy, and clock-gating override state.
- MMEA2 performance counter state and latency-sampling filter state.
- Link-manager and miscellaneous arbitration behavior such as early write return, relative priority participation, dynamic mode thresholds, reconnect/idle timing, and chip-select switching preferences.

The central invariant is exact pairing between every visible field's mask and shift. Many fields share regular encodings, but callers must use the matching register/field pair rather than reusing a visually similar macro from another MMEA instance or read/write path.

## Dependencies And Integration Points

- `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v1_8.c` includes this header and `mmhub_1_8_0_offset.h`, making the pair the MMHUB 1.8.0 register-address and bitfield contract.
- `mmhub_v1_8.c` has RAS register lists that reference `regMMEA2_CE_ERR_STATUS_LO/HI`, `regMMEA3_CE_ERR_STATUS_LO/HI`, `regMMEA2_UE_ERR_STATUS_LO/HI`, and `regMMEA3_UE_ERR_STATUS_LO/HI`. The MMEA2 field macros for CE/UE status are in this chunk; the MMEA3 CE/UE field macros are outside this line range.
- Generic AMDGPU/SOC15 register helpers such as `SOC15_REG_ENTRY`, `SOC15_REG_FIELD`, `RREG32_SOC15`, `WREG32_SOC15`, and field set/get helpers depend on the generated naming convention.
- Runtime users outside this header handle MMIO access, VM/MMHUB setup, RAS collection, performance counter programming, and any hardware initialization that consumes MMEA arbitration or credit fields.
- The file is generated hardware-description data. Its practical source of truth is the ASIC register database, not hand-maintained local logic.

## Risks And Invariants

- Numeric fidelity is critical. A changed mask or shift can silently corrupt hardware programming while leaving C compilation intact.
- Boundary truncation affects analysis and validation: `MMEA2_IO_WR_PRI_URGENCY_MASKING` is incomplete at the beginning, and `MMEA3_LATENCY_SAMPLING` is incomplete at the end.
- Repeated register families are easy to confuse. DRAM, GMI, and IO blocks reuse similar field layouts; read and write paths often mirror each other; MMEA2 and MMEA3 names are also structurally similar.
- Generated names ending in `MASK_MASK` are not typos. Parsers or migration tools that normalize duplicated suffixes can break legitimate field names.
- Some fields are status/control bits with side effects in consumers, such as `CLEAR_ERROR_STATUS`, `CLEAR`, `CLEAR_ALL`, error-injection enables, request-block controls, and clock-gating overrides. The header does not express side effects; callers must know them from hardware documentation and driver logic.
- Full-width and high-bit masks such as counter fields and `DISTRIBUTE_POOL` must be preserved with correct integer width and suffixes.
- The visible MMEA2 diagnostics and error controls are RAS-sensitive. Misinterpreting `ERR_INFO_VALID_FLAG`, `STATUS_VALID_FLAG`, ECC/parity/fed counts, memory IDs, or poison flags can cause incorrect fault reporting or clearing.
- Address-block comments are metadata only. They help group generated registers but do not define C symbols.

## Unresolved Cross-Chunk References

- Lines before 14074 contain the missing `MMEA2_IO_WR_PRI_URGENCY_MASKING` shifts and earlier CID masks.
- Lines after 16398 contain the `MMEA3_LATENCY_SAMPLING` masks and subsequent MMEA3 performance counter/error/diagnostic register definitions.
- MMEA3 CE/UE error-status fields referenced by `mmhub_v1_8.c` are not visible in this chunk.
- Register addresses and base indices are in `mmhub_1_8_0_offset.h`, not in this shift/mask header.
- Runtime behavior for VM setup, RAS handling, performance counter use, clock-gating, and arbitration programming is implemented in driver C files outside this generated header.
- Field semantics beyond symbolic names, including legal values and side effects, require the hardware register specification or generated source database.
