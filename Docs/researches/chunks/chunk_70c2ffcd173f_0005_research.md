# Chunk Research: chunk_70c2ffcd173f_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_8_0_sh_mask.h`
Line range: 9437-11755

## Scope

This chunk is a generated-style AMD MMHUB 1.8.0 register field mask header slice. It contains preprocessor constants only: no functions, structs, enums, executable statements, include directives, or include guard boundaries are visible in this range.

The range defines 2,190 `#define` entries and 128 comment/register headings. Each register field is exposed as a pair of compile-time macros using the standard AMD register-header convention: `REGISTER__FIELD__SHIFT` gives the low bit position and `REGISTER__FIELD_MASK` gives the packed field mask. Consumers combine these definitions with matching register address macros from `mmhub_1_8_0_offset.h`.

## APIs And Data Defined

The chunk starts inside the `MMEA0_GMI_RD_PRI_QUEUING` register group and continues through the end of the `MMEA0` EA decode block, then enters `addressBlock: aid_mmhub_ea_mmeadec1` and covers the first part of the `MMEA1` block through the beginning of `MMEA1_IO_WR_CLI2GRP_MAP0`.

The `MMEA0` portion defines field metadata for:

- GMI read/write priority controls: queuing, fixed coefficients, urgency coefficients and modes, urgency masking for CIDs 0-31, and quantum priority thresholds.
- IO read/write client grouping and priority controls: CID-to-group maps, combine flush controls, group burst limits, aging, queuing, fixed priority, urgency, urgency masks, and quantum priority thresholds.
- SDP arbitration and request controls: DRAM/GMI/final arbitration burst limits, early switch controls, read-only VC bits, error actions, DRAM/GMI/IO priority values, tag and response credits, tag reserves, VCC/VCD reserves, request pass/chain override bits, block levels, and inner-domain mode.
- MMEA0 miscellaneous and observability registers: relative priority selection, early write return by VC, link manager thresholds and delays, CS favor/switch controls, latency sampling selectors, performance counter low/high payload fields, per-counter configuration, and result-control triggers.
- MMEA0 error and resilience registers: uncorrectable and correctable error status low/high fields, DSM control and error-injection control registers, clock-gating/test control, EDC mode, generic error status, throttle/blocking state, and always-on link manager hysteresis fields.

The `MMEA1` portion defines the same style of metadata for the beginning of the second EA decode instance:

- DRAM read/write CID-to-group maps for CIDs 0-31, group-to-VC maps, lazy request accumulation controls, CAM depth/reorder controls, page burst limits, aging/queuing/fixed/urgency priority controls, and quantum priority thresholds.
- GMI read/write CID-to-group maps for CIDs 0-31, group-to-VC maps, lazy controls, CAM controls, page burst limits, aging/queuing/fixed/urgency controls, urgency masking for CIDs 0-31, and quantum priority thresholds.
- IO read CID-to-group maps for CIDs 0-31 and the first fields of the IO write CID-to-group map for CIDs 0-15.

Many layouts are repeated with predictable read/write and DRAM/GMI/IO variants. Examples include two-register CID maps where CIDs 0-15 and 16-31 use 2-bit fields, four-group priority coefficient layouts using 3-bit fields, urgency mode bits at positions 12-15, quantum threshold registers with four 8-bit thresholds, and urgency mask registers with one bit per CID.

## Control Flow

There is no runtime control flow in this chunk. The macros influence control flow only indirectly through driver code that uses token-pasting helpers or direct mask/shift expressions to construct, read, or decode MMIO register values.

Typical consuming flow:

1. MMHUB 1.8 driver code includes `mmhub_1_8_0_offset.h` for register addresses and `mmhub_1_8_0_sh_mask.h` for field masks and shifts.
2. Code uses helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, `RREG32_SOC15`, `WREG32_SOC15`, or RAS table helpers with the matching `reg...` address macros.
3. Register values assembled from these masks and shifts are written to MMHUB hardware, or register readback values are decoded for status, RAS, diagnostics, or setup decisions.

Within this line range, the data primarily describes EA arbitration, request grouping, priority and fairness policy, credit reservation, performance counters, latency sampling, error status, and DSM/error-injection fields. It does not implement those policies locally.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. The defined constants describe mutable hardware state in the MMHUB EA decode blocks:

- Request routing state maps client IDs to arbitration groups and groups to virtual channels for DRAM, GMI, and IO paths.
- Arbitration state controls burst limits, queue/fixed/urgency priority coefficients, aging rates, urgency masking, request accumulation, CAM depths, reorder limits, chain behavior, and read/write priority values.
- Credit state controls tag limits, response credits, and virtual-channel credit reserves.
- Observability state configures latency samplers and MMEA0 performance counters.
- Error state exposes CE/UE status fields, generic error status, EDC mode, DSM controls, and injection/test knobs.
- Clock and miscellaneous state includes clock-gating override fields, link manager behavior, request blocking, throttle indicators, and always-on link manager fields.

If a field value is wrong, the failure mode is not local memory corruption in this header. The risk is silent hardware misprogramming by consumers: incorrect masks or shifts could route clients to the wrong group, select the wrong VC, misconfigure fairness/urgency, hide or misreport RAS state, or touch reserved/test fields.

## Dependencies

- The direct C consumer visible in this tree is `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v1_8.c`, which includes both `mmhub/mmhub_1_8_0_offset.h` and `mmhub/mmhub_1_8_0_sh_mask.h`.
- The matching offset header, `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_8_0_offset.h`, supplies the `reg...`, `mm...`, and related address constants. This chunk supplies only field positions and masks.
- AMDGPU register helper macros such as `REG_SET_FIELD`/`REG_GET_FIELD` depend on exact macro spelling in the `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` forms.
- RAS registration in `mmhub_v1_8.c` references MMEA CE/UE status register addresses, including `MMEA0` and `MMEA1`; decoding those status payloads depends on the corresponding status masks defined in this header family.
- Similar MMEA layouts appear in other MMHUB generated headers such as `mmhub_2_0_0_sh_mask.h`, but this chunk is hardware-version-specific and should not be assumed interchangeable with another ASIC generation.

## Risks And Invariants

- Numeric fidelity is the primary invariant. A one-bit shift or mask error can compile cleanly while programming or decoding the wrong hardware field.
- Macro names are an API. Renaming a register or field macro can break token-pasting register helpers even when the numeric value is unchanged.
- Repeated register families must stay aligned across read/write, DRAM/GMI/IO, and MMEA instance variants. Copy/paste drift in a repeated `CID`, `GROUP`, or `VC` field would be hard to detect at compile time.
- CID maps pack 16 two-bit fields per 32-bit register. Consumers must pair `MAP0` with CIDs 0-15 and `MAP1` with CIDs 16-31; using the wrong half silently assigns the wrong clients.
- Urgency mask registers are full 32-bit CID bitmaps. Code that treats them as four-group controls would conflate client-level and group-level policy.
- Several fields expose control over error injection, DSM irritator data, clock/test overrides, request blocking, and throttling. Accidental writes through these masks could affect reliability diagnostics or request forward progress.
- Some fields intentionally use full-width or high-bit masks such as `0xFFFFFFFFL`, `0xFF000000L`, or `0x80000000L`; signedness assumptions in consumers would be unsafe.
- This file has generated-register-header characteristics. Manual edits risk diverging from the authoritative hardware register database and from the paired offset header.

## Unresolved Cross-Chunk References

- Lines before this chunk contain the `MMEA0_GMI_WR_PRI_AGE` register group and the `//MMEA0_GMI_RD_PRI_QUEUING` heading. This chunk starts at the remaining `MMEA0_GMI_RD_PRI_QUEUING` field definitions, so the heading for the first visible register is outside the requested range.
- Lines after this chunk complete `MMEA1_IO_WR_CLI2GRP_MAP0` by adding the remaining `CID13_GROUP`, `CID14_GROUP`, and `CID15_GROUP` mask definitions, then continue into `MMEA1_IO_WR_CLI2GRP_MAP1` and later `MMEA1` register groups.
- The full header's include guard, earlier `MMEA0` DRAM/GMI setup groups, later `MMEA1` IO/SDP/error groups, additional MMEA instances, and closing `#endif` are outside this chunk.
- Absolute MMIO addresses, register instance offsets, and base-index metadata are outside this file in `mmhub_1_8_0_offset.h`; this chunk alone cannot locate registers in the MMIO aperture.
- The actual programming policy for arbitration coefficients, priorities, credits, urgency masks, DSM/error injection, and RAS handling is outside this generated mask chunk. The visible consumer search shows the header included by `mmhub_v1_8.c`, but most fields in this range appear to be hardware contract data rather than directly referenced by symbolic name in that file.
