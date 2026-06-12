# Chunk Research: chunk_33165a05c374_0003

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_0_sh_mask.h`
Line range: 4745-7096

## Scope

This chunk is a generated AMDGPU MMHUB 1.0 register field mask/shift header slice. It contains only C preprocessor constants for MMEA register bitfields, using the usual generated naming scheme:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

There are no functions, structs, enums, or local executable statements. The effective API is the macro surface consumed by SOC15 register helpers and MMIO read/modify/write code elsewhere in the AMDGPU driver.

## Register Areas Covered

The chunk begins inside `MMEA0_IO_WR_PRI_URGENCY_MASK`, covering only `CID24_MASK` through `CID31_MASK` in this range. The earlier client-ID masks for that same register are in the previous chunk.

Lines 4753-5297 complete the visible MMEA0 block with IO priority quantum thresholds, SDP arbitration/priority/credit/reserve controls, request controls, miscellaneous QoS/debug/error bits, latency sampling, performance counters, EDC counters, DSM/error-injection controls, clock-gating test controls, EDC mode/status, and `MISC2`.

Lines 5298-5716 start the MMEA1 block with DRAM client-to-group maps, group-to-VC maps, lazy controls, read/write CAM controls, page burst controls, read/write priority aging/queuing/fixed/urgency/quantum registers, and address-normalization registers.

Lines 5717-6266 define MMEA1 DRAM address decode fields, including bank configuration, miscellaneous address decode configuration, address hash controls for banks/PC/chip-selects, harvest enable, address decoder 0 and 1 base addresses, masks, address configuration, address selection, column selection, and row-mask selection for primary and secondary chip-select pairs.

Lines 6277-6715 define MMEA1 IO path mapping and priority controls: read/write client-to-group maps, combine flush controls, group burst controls, priority aging/queuing/fixed/urgency registers, full `CID0`-`CID31` urgency masks for read and write paths, and read/write priority quantum thresholds.

Lines 6724-7096 define MMEA1 SDP, monitoring, EDC, and DSM fields: SDP arbitration, final arbitration limits and read-only VC bits, DRAM/IO priority nibbles, tag and VC credit reserve registers, request controls, miscellaneous status/control bits, latency sampling, performance counters, EDC counters, and the beginning of DSM control register `MMEA1_DSM_CNTLA`.

## APIs And Consumers

The macros are compile-time constants for field extraction and composition. Consumers typically pair these definitions with register-offset macros from the matching generated `*_d.h` header and with helper macros such as `SOC15_REG_FIELD`, `REG_SET_FIELD`, or equivalent AMDGPU/SOC15 accessors.

The chunk is known to be consumed by MMHUB EDC handling code. For example, `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v9_4.c` references `MMEA0_EDC_CNT`, `MMEA0_EDC_CNT2`, `MMEA1_EDC_CNT`, and related fields through `SOC15_REG_FIELD(...)` entries. This confirms that at least the EDC counter macros here form part of a driver-visible table for reporting or handling memory error counters.

The register names indicate two parallel MMEA instances, `MMEA0` and `MMEA1`. `MMEA0` is only partially represented in this chunk, while `MMEA1` is represented from its DRAM mapping block through part of its DSM controls.

## Control Flow

There is no local C control flow in this header. The implied hardware programming flow is external:

- Priority programming code maps DRAM and IO client IDs into groups, maps groups into virtual channels, configures aging/queuing/fixed/urgency policy, applies urgency masks, and programs quantum thresholds.
- Address decode setup code configures base/limit/offset, bank mapping, hashing, chip-select masks, selection muxes, and row/column selection fields before the MMHUB path can route memory traffic correctly.
- SDP setup code programs arbitration burst limits, priority nibbles, tag limits, response credits, and VC reserve pools that gate transaction scheduling.
- Monitoring code configures latency samplers and performance counters, then reads low/high counter values or result-control status fields.
- Reliability and debug code reads EDC counters, configures EDC mode/status, and may use DSM/error-injection controls for diagnostics.

All ordering, polling, locking, and reset sequencing is in consumers or hardware documentation, not in this chunk.

## State

The state modeled here is hardware-visible register state:

- Traffic classification state: DRAM and IO client-to-group maps, group-to-VC maps, urgency masks by client ID, and read/write priority settings.
- Arbitration and credit state: burst limits, read-only VC flags, tag limits, read/write response credits, VC credit reserves, and request control fields.
- Address routing state: address normalization, DRAM bank configuration, hash selection, harvest enablement, chip-select base/mask/configuration, address-selection fields, column selection, and row-mask selection.
- Observability state: latency sampler filters, performance counter selectors/modes/enable/clear bits, counter values, and result counter control fields.
- Reliability/debug state: EDC counter fields for SEC/DED/SED counts across DRAM, IO, GMI, tag, command, data, and page memories; DSM irritator data, single-write controls, and error-injection controls.
- Miscellaneous control state: gating/test controls, miscellaneous status/control masks, and MMEA0/MMEA1-specific request and debug fields.

## Dependencies

This header depends on sibling generated address headers for the `mm<REGISTER>` offsets. It also depends on AMDGPU/SOC15 register access helpers to combine offsets, instances, masks, and shifts into actual MMIO operations.

The values are hardware contract data. There is no runtime validation that a field value fits a mask, that a mask/shift pair belongs to the intended register, or that a register exists on a particular ASIC revision. Those checks, if any, must occur in higher-level MMHUB and ASIC-specific code.

## Risks

- A wrong mask or shift silently changes MMIO programming. Since these are raw constants, misuse is compile-time valid but can alter unrelated hardware bits.
- Many MMEA0 and MMEA1 fields are structurally similar. Copying a field between instances or between DRAM and IO paths can compile while targeting the wrong register or traffic class.
- Several groups use repeated field names such as `GROUP0_THRESHOLD`, `VC0`, `CID<n>_MASK`, `PRIORITY`, `ENABLE`, and `CLEAR`. Consumers must keep the register prefix intact when using field helper macros.
- Full-width and high-bit masks use `L` suffixed constants. Consumers should avoid signed-width assumptions and should use the driver’s normal unsigned register types.
- DSM and EDC fields are diagnostic/reliability controls. Incorrect writes can change error-injection behavior or clear/alter status that other error handling expects.
- The chunk starts and ends in the middle of register families, so a report or generator that treats this range as complete would miss fields from adjacent chunks.

## Unresolved Cross-Chunk References

- Lines before 4745 contain the start of `MMEA0_IO_WR_PRI_URGENCY_MASK`, including `CID0_MASK` through `CID23_MASK`, and earlier MMEA0 register groups.
- Lines after 7096 continue `MMEA1_DSM_CNTLA` with `GMIRD_PAGEMEM` and `GMIWR_PAGEMEM` fields, then continue into later MMEA1 DSM/error-injection and possible trailing MMHUB register groups.
- Register address definitions for all `MMEA*` names are outside this `*_sh_mask.h` chunk and must be resolved through the corresponding MMHUB generated address header.
- Enumerated meanings, reset values, valid programming sequences, and per-ASIC availability are not encoded here; they must be inferred from hardware documentation or from AMDGPU MMHUB consumer code.
