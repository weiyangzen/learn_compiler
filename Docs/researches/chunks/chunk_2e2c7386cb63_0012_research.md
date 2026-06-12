# Chunk Research: chunk_2e2c7386cb63_0012

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_7_sh_mask.h`  
Line range: 25912-28266

## Scope

This chunk is a generated-style AMD MMHUB 1.7 register shift/mask header segment. It contains only C preprocessor constants for register bit positions and masks; it defines no functions, structs, enums, storage, includes, or executable statements.

The range starts inside `MMEA5_GMI_RD_CLI2GRP_MAP1` with the final `CID29`-`CID31` group shifts and the `CID16`-`CID31` masks. It then covers the rest of the visible MMEA5 GMI scheduling fields, address normalization and address decode fields, IO scheduling fields, SDP arbitration/credit fields, miscellaneous latency and link-manager controls, performance counter controls, EDC counters, and the beginning of DSM error-injection controls. The range ends inside `MMEA5_DSM_CNTL2` after `GMIWR_CMDMEM_ENABLE_ERROR_INJECT__SHIFT`.

## APIs And Macro Surface

The public surface is macro-only. Each visible register field follows the generated convention:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

These constants are meant to be paired with matching MMHUB 1.7 register address/offset macros from sibling generated headers, then consumed by AMDGPU register helpers or open-coded MMIO read-modify-write logic. The chunk contributes 2,174 visible `#define` entries.

Major visible macro families include:

- `MMEA5_GMI_*`: GMI read/write client-to-group maps, group-to-VC maps, lazy request accumulation, CAM depth/reorder controls, page burst control, age/queue/fixed/urgency/urgency-mask arbitration, and priority quantums.
- `MMEA5_ADDRNORM*`: base/limit/offset/megabase/megalimit address range fields, legacy MMIO hole enable, interleave channel/die/socket selection, DRAM/GMI hole controls, non-power-of-two channel configuration, global and masking controls.
- `MMEA5_ADDRDEC*`: bank and miscellaneous address decode controls, DRAM/GMI harvest forcing, per-address-decoder base addresses for chip selects and secondary chip selects, masks, address configuration, address selects, column selects, and row/module selects. The repeated `ADDRDEC0`, `ADDRDEC1`, and `ADDRDEC2` blocks share the same layout.
- `MMEA5_IO_*`: IO read/write client-to-group maps, combine flush controls, group burst, age/queue/fixed/urgency/urgency-mask arbitration, and priority quantums.
- `MMEA5_SDP_*`: SDP DRAM/GMI/final arbitration, DRAM/GMI/IO priority, tag/response credits, VC tag reserve and VCC/VCD reserve pools, and request pass/chain/block overrides.
- `MMEA5_MISC` and `MMEA5_LATENCY_SAMPLING`: relative priority toggles, early write return per VC, link-manager thresholds/delays, midchain/last-CS arbitration preferences, write-to-read switching policy, and two latency sampler selectors.
- `MMEA5_PERFCOUNTER*`: low/high counter result field placement, two performance counter configuration registers, and performance result control for selecting, triggering, enabling, clearing, and saturating counters.
- `MMEA5_EDC_CNT*` and `MMEA5_DSM_CNTL*`: SEC/DED/SED error count fields across DRAM, GMI, IO, return-tag, and MAM memories, plus DSM irritator and error-injection control fields.

## Control Flow

There is no runtime control flow in this chunk. The implied programming flows are encoded by the register groupings and field names:

- Traffic scheduling setup can map GMI/IO clients to four groups, map groups to virtual channels, tune lazy accumulation thresholds/timeouts, set CAM depth/reorder limits, and configure age/fixed/urgency/quantum arbitration for read and write traffic.
- Address setup can enable address ranges, set base/limit addresses, choose interleave geometry, apply high-address offsets, configure DRAM/GMI holes, and program repeated address decoder instances for chip-select, secondary chip-select, column, row/module, bank, and harvest behavior.
- SDP setup can configure burst limits, early read/write switching, read-only VC behavior, throttling, response/tag credit limits, per-VC reserve pools, and request override/blocking modes.
- Debug and telemetry paths can select latency samplers, configure performance counters, read low/high counter result fields, and inspect EDC counters.
- Error-injection/debug flows are implied by DSM single-write, irritator-data, and error-inject enable/delay selectors, but the header does not say which fields are safe outside validation or manufacturing contexts.

All actual sequencing, polling, locking, reset ordering, and register writes must be implemented by consumers elsewhere in the driver.

## State Represented

The constants describe hardware-visible MMHUB state rather than C state:

- Client classification state: 2-bit per-client group assignments for GMI and IO clients, split across map0/map1 registers for client IDs 0-15 and 16-31.
- Virtual-channel and arbitration state: group-to-VC selection, group delay, request accumulation thresholds, page/group burst, queue enable/disable, fixed priority, age, urgency, urgency masking by priority/client/VC, and priority quantum values.
- Address normalization state: valid address ranges, base/limit addresses, destination fabric IDs, interleave channel/die/socket fields, address-select fields, legacy MMIO hole enable, high-address offset enable/value, and DRAM/GMI hole/NP2/global/masking controls.
- Address decode state: bank masks, bank group selection/interleave, channel/PCH/CS/RM masks, harvest force bits, per-decoder base/mask/config/select/column/row-module mapping for primary and secondary chip selects.
- SDP resource state: burst and throttle controls, read-only VCs, error/halt behavior, tag limit, write/read response credits, per-VC tag reserve, VCC/VCD credit reserve, pool distribution, chain/pass/block request controls, and inner domain mode.
- Observability state: latency sampler source/direction/VC selectors, performance counter select/range/mode/enable/clear fields, result select/start/stop triggers, clear-all, enable-any, and stop-on-saturate controls.
- Reliability and injection state: EDC SEC/DED/SED count fields for command/page/data/tag memories and DSM controls for injecting or irritating selected DRAM, GMI, IO, return-tag, and MAM memories.

## Dependencies

This chunk depends on the broader generated AMD register header ecosystem:

- Matching MMHUB 1.7 offset/address definitions are required to turn these field masks into concrete register accesses.
- AMDGPU code must use the same macro naming convention when composing and extracting fields, typically via register helper macros that shift values into masks or read values back out.
- Correctness depends on the hardware register specification and the generator that emitted both this `*_sh_mask.h` file and the corresponding address headers.
- The repeated block structure depends on adjacent chunks for complete register families: this chunk starts after the beginning of `MMEA5_GMI_RD_CLI2GRP_MAP1` and ends before the rest of `MMEA5_DSM_CNTL2`.

No local type, function, global-data, include, or link-time dependency is introduced by this chunk itself.

## Risks

- The line range starts mid-register. `MMEA5_GMI_RD_CLI2GRP_MAP1` is incomplete without the prior chunk, including earlier `CID16`-`CID28` shifts and the register comment.
- The line range ends mid-register. `MMEA5_DSM_CNTL2` lacks the remaining GMI write/page, IO, MAM, delay, and mask definitions that continue after this chunk.
- These macros compile even if a field is used with the wrong register address. The repeated `GMI`/`IO`, read/write, and `ADDRDEC0`/`ADDRDEC1`/`ADDRDEC2` layouts make copy/paste or generated-name mixups easy to miss in review.
- The header exposes only bit placement, not access semantics. Names such as `*_CNT`, `*_CLEAR`, `*_ENABLE_ERROR_INJECT`, `*_ENABLE_SINGLE_WRITE`, `*_HALTREQ_ON_ERROR`, and `*_ERREVENT_ON_ERROR` imply side effects or status behavior that must be confirmed in register documentation or in consumers.
- Many fields affect MMHUB arbitration, address decoding, fabric destination, interleave, harvest, credits, and throttling. Incorrect values could misroute memory traffic, starve clients, break chip-select mapping, or trigger fatal MMHUB errors.
- DSM and EDC controls are particularly sensitive: enabling injection or single-write DSM behavior accidentally could corrupt validation state, create artificial errors, or disturb normal memory-hub operation.
- The `L`-suffixed masks are plain integer constants. Consumers must still preserve reserved bits and use the correct register width and MMIO access ordering.

## Unresolved Cross-Chunk References

- Previous chunk: needed to complete `MMEA5_GMI_RD_CLI2GRP_MAP1`, including the comment and all earlier client group shifts.
- Previous chunk: needed to understand which MMEA5 register families immediately precede GMI client-to-group mapping and whether the same DRAM scheduling pattern appears before this GMI/IO segment.
- Next chunk: needed to complete `MMEA5_DSM_CNTL2` masks and any following DSM registers, especially the remaining error-inject delay controls.
- Next chunk: needed to determine whether DSM controls continue into additional counters, status, clear, or debug registers.
- External consumers: needed to identify which fields are programmed during normal MMHUB init, which are debug-only, which counters are read/clear-on-read or saturating, and which error-injection fields are gated by runtime debug paths.
