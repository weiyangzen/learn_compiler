# Chunk Research: chunk_e089f7cd235c_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_8_0_sh_mask.h`
Line range: 9312-13973

## Scope

This chunk is a large middle slice of the generated-style GFX 8.0 shader/register mask header. It contains only C preprocessor `#define` constants that describe register bit masks and bit shifts. There are no functions, structs, enums, inline helpers, includes, conditionals, or executable statements in the requested range.

The chunk starts inside the `RLC_SPM_IA_PERFMON_SAMPLE_DELAY` field group and ends inside the `SQ_THREAD_TRACE_MASK` field group. It covers register-field definitions for RLC streaming/perfmon and virtualization controls, SPI pixel/shader input and shader-program state, CGTS/CGTT clock gating/test controls, SQ/SQC shader queue configuration and counters, and the start of SQ thread-trace control.

## APIs And Exports

The API surface is the set of exported preprocessor macros. Each register field is represented by a pair of macros:

- `<REGISTER>__<FIELD>_MASK`, a hexadecimal bit mask.
- `<REGISTER>__<FIELD>__SHIFT`, the corresponding low-bit shift.

Major macro families visible in this chunk:

- `RLC_SPM_*`: streaming performance monitor sample-delay fields for IA, SC, TCC, TCA, TCP, TA, TD, VGT, SPI, SQG, SX, DBR/CBR instances, plus global mux select, ring read pointer, and segment threshold fields.
- `RLC_GPU_IOV_*` and `RLC_GPM_VMID_THREAD2`: SR-IOV/virtualization control and status fields for VF enablement, command/config registers, active function IDs, time quanta for PF and VF0-VF15, microcode and scratch windows, F32 control/reset, SDMA preempt/save/restore status, SMU/RLC responses, reset requests, interrupt disable/force, busy status, scheduler data, and scheduler interrupt bits.
- `SPI_PS_INPUT_CNTL_0` through `SPI_PS_INPUT_CNTL_31`: repeated pixel-shader input control fields, including attribute offsets, default values, flat shading, cylindrical wrap, point-sprite texture selection, duplication, FP16 interpolation, secondary-attribute defaults, and attribute-valid bits. Entries 0-20 expose the fuller field set; entries 21-31 omit some trailing attribute-1 validity fields.
- `SPI_*` graphics/shader controls: VS output count, PS input enable/address masks, interpolation and barycentric controls, temporary-ring sizing, shader export formats, arbiter priorities/cycles, debug/trap control, reset/debug controls, compute queue reset, resource reservation masks/enables for CU0-CU15, compute wavefront context save, PS wave ID limit, phase/start/config/debug controls, debug-read/status registers, and SPI perfcounter select/count/bin fields.
- `CGTS_*` and `CGTT_*`: clock-gating/test and clock-throttle controls for SM, TCC, CU0-CU15 subblocks, SPI, PC, BCI, SQ, and SQG. The CU groups repeat SP0, LDS/SQ, TA/SQC or TA, SP1, and TD/TCP control register field layouts.
- `SPI_WF_LIFETIME_*`, `SPI_SLAVE_DEBUG_BUSY`, `SPI_LB_*`, `SPI_GDS_CREDITS`, `SPI_SX_*`, and `SPI_CSQ_*`: wavefront lifetime limits/status, debug busy flags, load-balancer data, GDS credits, SX export/scoreboard buffer sizing, and CSQ active wavefront status/counts.
- `SPI_SHADER_*`: trap-screen, trap-base, trap-memory, program-address, program-resource, late-allocation, and user-data fields for PS, VS, GS, ES, HS, and LS shader stages. These define resource bits such as VGPR/SGPR counts, priority, float mode, privilege, DX10 clamp, debug/IEEE mode, scratch enable, user SGPR count, trap present, exception enables, LDS size, stream-out enables, wave limits, CU masks, group FIFO depth, and per-stage user data.
- `SQ_*`, `SQC_*`, `CC_GC_*`, `GC_USER_*`, `CC_SQC_*`, and `USER_SQC_*`: shader queue and shader cache configuration fields, random wave priority, register credits, FIFO sizes, DSM controls, shader-rate configuration, interrupt controls, SQC bank-disable controls, SQ perfcounter control/mask/count/select fields, SQ clock controls, ALU/TEX/LDS forced-CU masks, power throttle parameters, SQ time registers, and the beginning of SQ thread-trace base/size/mask fields.

Because these are preprocessor definitions, consumers get them by including this header. There is no C symbol linkage.

## Control Flow

There is no direct runtime control flow in this chunk. The only "flow" is declarative ordering:

1. Continue the RLC SPM performance-monitor sample-delay definitions from the previous chunk.
2. Define RLC GPU IOV virtualization/scheduler bitfields.
3. Switch into SPI pixel input, shader interpolation, shader debug, resource reservation, performance counter, lifetime, and shader-program register fields.
4. Emit repeated CGTS CU0-CU15 and CGTT clock-control field layouts.
5. Define SQ/SQC configuration and counter fields.
6. Enter SQ thread-trace fields and stop before the final shift macro for the visible `SQ_STALL_EN` field.

Runtime driver control flow outside this header will typically combine `_MASK` and `__SHIFT` macros to construct or decode MMIO register values. This chunk does not show those reads/writes, ordering requirements, locking, polling loops, or hardware sequencing.

## State And Data Model

The represented state is hardware register bit layout for the AMD GFX 8.0 graphics/shader block, not software-owned mutable state.

- Most macros describe 32-bit register fields. Full-width data/register fields use `0xffffffff` masks and shift `0x0`.
- Reserved fields are explicitly represented in several RLC and SPI/SQ control registers, documenting bits callers should avoid changing or should preserve through read-modify-write operations.
- Repeated indexed register families encode positional hardware structure: 32 pixel-shader input controls, 16 CU resource-reservation masks and enables, 16 CU CGTS control groups, multiple SPI and SQ performance counters, and per-stage shader resource/user-data banks.
- Stage-specific shader resource registers share a common pattern but are not identical. PS, VS, GS, ES, HS, and LS differ in fields such as VGPR component count, CU group enable/disable, stream-out enables, LDS size, wave-limit placement, and group FIFO depth.
- The perfcounter families split setup state from sampled/readback state: select/control/bin/mask registers configure event capture, while LO/HI counter registers expose accumulated values.
- The RLC GPU IOV block models virtualization scheduler state, including command execution/status, active PF/VF function identity, per-VF time quanta, VF reset requests, SDMA save/restore status, interrupt masks/forcing, and busy state.

The chunk itself mutates no state. State changes occur only when downstream driver code uses these macros while writing MMIO or indexed registers.

## Dependencies

This chunk depends on the surrounding header context for:

- The file-level include guard `GFX_8_0_SH_MASK_H`, opened before the chunk and closed after it.
- The generated naming convention shared by the rest of `gfx_8_0_sh_mask.h`.
- Matching register offset/address definitions in nearby AMDGPU generated headers, especially files that map register names to MMIO or indexed addresses. This chunk defines only field masks and shifts, not register addresses.
- Consumers in AMDGPU GFX 8.0 initialization, ring setup, shader setup, power/clock-gating, virtualization, debugging, and performance-monitoring code that include this header and refer to exact macro names.
- Hardware documentation or generator inputs that define the authoritative bit positions. No generator metadata or semantic comments are visible in this range.

There are no local include directives or type dependencies in the chunk.

## Risks And Invariants

- Boundary integrity is important. Line 9312 is the `__SHIFT` half of a field whose `_MASK` macro is on line 9311, outside this chunk. Line 13973 is the `_MASK` half of `SQ_THREAD_TRACE_MASK__SQ_STALL_EN`; its `__SHIFT` macro is on line 13974, outside this chunk.
- Field pairs must remain synchronized. Changing a mask without the matching shift, or vice versa, can silently corrupt register packing/unpacking.
- The repeated families are vulnerable to one-off generator or manual-edit drift. SPI PS input controls, CU reservation/enables, CGTS CU groups, shader-stage resource registers, and SQ perfcounter selects look similar but contain intentional per-index or per-stage differences.
- Reserved-bit masks are a hardware contract. Downstream writers should preserve or program only documented fields; treating reserved masks as usable bits can create undefined hardware behavior.
- Full-width fields such as data, response, address, counter, and user-data macros all use shift zero. A bulk formatter or validator that assumes every register has narrow subfields could misclassify these as missing layout detail.
- Some macro names contain repeated `MASK` tokens by design, for example `SQ_THREAD_TRACE_MASK__VM_ID_MASK_MASK`; tools that parse names by simple suffix stripping need to handle field names that themselves end in `MASK`.
- This file is likely generated from ASIC register specifications. Manual changes to masks or shifts may compile cleanly while breaking GPU initialization, shader dispatch, profiling, virtualization, or debug/trace behavior at runtime.

## Unresolved Cross-Chunk References

- The `RLC_SPM_IA_PERFMON_SAMPLE_DELAY__PERFMON_SAMPLE_DELAY_MASK` macro immediately preceding this chunk is needed to complete the first visible field pair.
- The `SQ_THREAD_TRACE_MASK__SQ_STALL_EN__SHIFT` macro immediately following this chunk is needed to complete the final visible field pair.
- Earlier chunks contain the header license, include guard opening, and many preceding register groups; later chunks contain the rest of SQ thread-trace fields and the include guard close.
- Register address macros and reset/default-value macros are outside this file range, so this chunk alone cannot identify the MMIO addresses, indexed access paths, reset values, or initialization order for these fields.
- Driver consumers that perform the actual register reads/writes are outside this chunk. The report can identify bitfield APIs but not the call sites, lock requirements, hardware sequencing, or runtime error handling that surround their use.
- The generator or hardware spec source for these field definitions is not visible here, so intentional differences among repeated SPI, CGTS, SQC, and SQ families must be verified against adjacent chunks or generated-source metadata during any broader audit.
