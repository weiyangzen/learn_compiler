# Chunk Research: chunk_37df1d08390c_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_7_2_sh_mask.h`
Line range: 4812-9362

## Scope

This chunk is a generated AMD GCA/GFX 7.2 register mask/shift header segment. It contains only C preprocessor `#define` constants for hardware register bit fields. There are no functions, structs, enums, includes, branches, loops, assignments, or executable statements.

The range starts in the middle of the `GRBM_STATUS2` field list: line 4812 is the `GRBM_STATUS2__ME2PIPE0_RQ_PENDING__SHIFT` half whose matching mask is immediately before the requested range. It then covers GRBM status, reset, debug, register-indexing, interrupt, scratch, and performance-counter fields; PA clip/setup/scissor viewport and debug fields; compute dispatch and compute shader state fields; RLC and RLC SPM fields; SPI pixel/compute/debug/resource/performance fields; and the beginning of CGTS clock-gating/test-control fields. The chunk ends after the first two `CGTS_CU0_LDS_SQ_CTRL_REG` definitions; the rest of that register's field definitions are in the next chunk.

The visible slice has 4,551 lines, all `#define` field-mask or field-shift macros. Most fields are emitted as paired `_MASK` and `__SHIFT` macros. Several field names themselves end in `_MASK`, producing generated names with `_MASK_MASK`, such as `GRBM_PERFCOUNTER0_SELECT__DB_CLEAN_USER_DEFINED_MASK_MASK`.

## APIs And Definitions

The public API surface is the generated macro namespace:

- `<REGISTER>__<FIELD>_MASK` constants for extracting or composing a field's raw bit mask within a 32-bit register.
- `<REGISTER>__<FIELD>__SHIFT` constants for the corresponding least-significant bit position.
- Full-register data fields use `0xffffffff` masks and shift `0x0`, such as counter low/high words, scratch registers, debug data registers, viewport scale/offset data, shader program addresses, and user data registers.
- Repeated register families encode hardware lanes, shader engines, viewports, counters, shader inputs, compute queues, and compute units by suffix number, for example `GRBM_STATUS_SE0` through `GRBM_STATUS_SE3`, `PA_CL_VPORT_*_0` through `_15`, `SPI_PS_INPUT_CNTL_0` through `_31`, and `SPI_RESOURCE_RESERVE_CU_0` through `_11`.

Major visible register groups are:

- `GRBM_*` fields for graphics register bus manager status, soft reset bits, debug index/data, GFX instance/SE/SH selection and broadcast writes, clock gating delays, read-error attribution, interrupt enables, global and per-SE performance counter selection, counter low/high words, scratch registers, and the `GRBM_NOWHERE` sink register.
- `PA_CL_*` fields for clipper viewport transforms, vertex output control, NaN/Inf handling, clip/cull controls, guard-band adjust registers, user clip planes, point radius/size/cull radius, clipper enhancements, and reset/debug controls.
- `PA_SU_*` fields for setup vertex control, point/line controls, primitive filtering, polygon offset controls, screen offset, line stipple state, and setup performance counters.
- `PA_SC_*` fields for scan converter antialiasing sample locations and masks, centroid priority, clip rectangles, edge rules, line and stipple control, mode controls, raster configuration, scissor/window/viewport bounds, viewport depth ranges, enhancement and FIFO sizing, EOV/stipple/screen-extent state, performance counters, trap-screen controls, and status/depth controls.
- `CGTT_PA_CLK_CTRL` and `CGTT_SC_CLK_CTRL` clock-control fields for PA and SC clock-gating/override state, followed by PA/SU/SC debug select/data registers and numerous clipper/setup/SXIFCCG debug registers.
- `COMPUTE_*` fields for dispatch initiator bits, grid dimensions, start/restart coordinates, per-dimension thread counts, pipeline/perf enable, program/TBA/TMA addresses, program resource limits, VMID, static thread management per shader engine, temporary ring size, thread trace enable, miscellaneous reserved fields, and 16 compute user data registers.
- `CSPRIV_*` fields for compute-private connect and thread-trace target/event fields.
- `RLC_*` fields for run-list controller control/debug, memory-controller control, status, safe mode, soft reset, memory sleep, perf monitor controls/counters, load balancing, GPM microcode and statistics, GPU clock capture, clock selection, power-gating controls, thread priority/enable/VMID, CGTT overrides, dynamic/static power-gating status and requests, load-balance CU masks and parameters, SMU PG controls, SERDES read/write controls and busy masks, GPM scratch/log/general registers, SPM VMID/interrupt/debug/perf monitor ring and sample-delay fields, mux selectors, and segment threshold.
- `SPI_*` fields for pixel shader input interpolation controls, input enable/address bitmaps, VS/PS input and barycentric controls, temporary ring size, shader position/Z/color formats, arbitration priorities and cycles, CDBG system controls for graphics/HP3D/compute pipes, wave-control percentages, graphics debug trap configuration and trap addresses, reset and compute queue reset, per-CU resource reservation and enable fields, PS max wave ID, SPI global config/debug controls, debug read/busy status, performance counter selects/select1/bins/data, and secondary config controls.
- `CGTS_*` fields at the end for state-machine control, read mux/data registers, TCC disable masks, user TCC disable masks, CU0 SP0 control, and the beginning of CU0 LDS/SQ control.

## Control Flow

There is no runtime control flow in this chunk. The macros are compile-time data consumed by AMDGPU register access code and register packing/unpacking helpers.

The typical consuming flow is:

1. A GFX 7.2 driver source includes this mask/shift header with the matching offset header.
2. Code reads a hardware register or prepares a register value using symbolic field names.
3. A field is extracted with the `_MASK` and `__SHIFT` pair, or composed by shifting a value and masking it into the target register word.
4. The resulting register value is written, polled, logged, or compared by the AMDGPU runtime.

This chunk changes driver behavior only indirectly. A wrong macro value can make otherwise valid C code inspect or modify the wrong bits in GRBM, PA, compute, RLC, SPI, or CGTS hardware state.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- The constants describe static bit layouts for GFX 7.2 hardware registers.
- Fields cover status-only state such as busy/ready/error bits, control state such as soft reset and debug overrides, shader and compute dispatch state, viewport/scissor/clip state, resource allocation state, and performance counter selection/data.
- Full-register `DATA`, `PERFCOUNTER_*`, address, dimension, user-data, and scratch fields expose complete 32-bit payloads; consumers must know from external hardware rules whether each register is read-only, write-only, read/write, latched, or side-effecting.
- Repeated per-engine and per-unit state is represented by distinct macro names rather than arrays. Examples include four shader engines in GRBM/PA/RLC contexts, 16 clip/scissor/viewports, 32 SPI pixel shader input controls, up to 8 compute debug pipe percentages, and 12 SPI resource reservation CU slots.
- Many fields represent hardware control planes with substantial effects when written by consumers: GRBM soft reset, `GRBM_GFX_INDEX` broadcast selection, compute program/resource registers, RLC power-gating and SERDES controls, SPI trap/debug/config/resource reservations, and CGTS clock-gating/test overrides.

## Dependencies

- This header depends on the generated AMD register naming convention used throughout AMDGPU: register name, double underscore, field name, and `_MASK` or `__SHIFT` suffix.
- It must remain in sync with the sibling offset header for GFX 7.2 registers. This chunk supplies bit positions only; it does not define register addresses.
- Consumers depend on common AMDGPU bitfield helpers or open-coded mask/shift operations. The macros are raw constants and do not enforce value range, signedness, access permission, or reserved-bit handling.
- Hardware semantics are external to this file. Reset values, legal enum values, write-one-clear behavior, read side effects, ordering rules, and required quiesce/idle conditions must be resolved from AMD hardware docs or the consuming AMDGPU code.
- The file has no local includes in this range, so all dependencies are by macro naming contract rather than by C declarations.
- Neighboring chunks are needed for complete definitions of registers split by line-range boundaries, especially `GRBM_STATUS2` at the start and `CGTS_CU0_LDS_SQ_CTRL_REG` at the end.

## Risks And Invariants

- Exact generated bit layout is the key invariant. A one-bit mask or shift error compiles cleanly but can read the wrong status bit or write a control value into an unrelated field.
- `_MASK` and `__SHIFT` macros must stay paired. Missing one half breaks consumers that use both symbolic names.
- Register-family repetition is intentional. Apparent duplication across `GRBM_STATUS_SE*`, `GRBM_SE*_PERFCOUNTER_SELECT`, `PA_CL_VPORT_*`, `PA_SC_VPORT_SCISSOR_*`, `SPI_PS_INPUT_CNTL_*`, `SPI_RESOURCE_RESERVE_CU_*`, and performance counter low/high registers should not be deduplicated by hand.
- Generated names with `_MASK_MASK` are not typos in this chunk; they arise when the hardware field is named `*_MASK`. Renaming these would break token-pasting or direct macro users.
- Broadcast and selector fields are high risk when used by consumers. `GRBM_GFX_INDEX__SE_BROADCAST_WRITES_MASK`, `SH_BROADCAST_WRITES`, and `INSTANCE_BROADCAST_WRITES` influence the addressing scope of later register writes, not just a local register value.
- Soft reset, debug override, power-gating, clock-gating, SERDES, trap, and compute queue reset fields require sequencing outside this file. The macros do not encode whether hardware must be idle, fenced, or firmware-owned before a write.
- Full-width `0xffffffff` data fields can invite unmasked writes by consumers. Correctness depends on external code preserving reserved bits where required.
- The chunk boundary is not semantically aligned. Treating this slice as independently complete would miss one `GRBM_STATUS2` mask before the range and most `CGTS_CU0_LDS_SQ_CTRL_REG` fields after the range.

## Unresolved Cross-Chunk References

- Previous chunk: `GRBM_STATUS2__ME2PIPE0_RQ_PENDING_MASK` is immediately before this range, and the earlier `GRBM_STATUS2` fields for command FIFO availability and pending requests start before line 4812.
- Previous chunk: the preceding `GRBM_STATUS` field list defines the broader GRBM busy/active context that leads into `GRBM_STATUS2`.
- Next chunk: `CGTS_CU0_LDS_SQ_CTRL_REG` continues after line 9362 with LDS override/busy/LS/SIMD-busy fields and SQ fields, so only the `LDS_MASK` and `LDS__SHIFT` pair is visible here.
- Next chunk: later CGTS CU control registers and the remainder of the generated header are needed to understand whether the CU0 SP/LDS/SQ pattern repeats for more units.
- External consumers are required to resolve how these masks are applied in runtime code, including register address selection, locking, firmware coordination, idle polling, and read/modify/write preservation.
