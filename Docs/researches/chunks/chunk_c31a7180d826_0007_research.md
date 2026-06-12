# Chunk Research: chunk_c31a7180d826_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_sh_mask.h`
Line range: 15127-17748

## Scope and Role

This chunk is part of a generated AMD GPU GC 12.1.0 register shift/mask header. It contains preprocessor macro definitions only: register field `__SHIFT` constants and corresponding `_MASK` constants. There are no C functions, structs, enums, inline helpers, or executable statements in this range.

The visible macro API covers several hardware register families:

- `CP_MES_*`: MES RS64-like control/status registers, counters, interrupt data registers, doorbells, local aperture/base/mask registers, data-cache controls, exception status, and metadata controls.
- `CP_MEC_*`: MEC RS64 controls and status, including program counter/vector registers, pipe reset/active/halt/step controls, interrupt and pending interrupt registers, cache operation controls, GP registers, local aperture registers, and interrupt data registers.
- `CP_CPC_*` and `CP_GFX_RS64_*`: CPC instruction-cache operation fields and GFX RS64 interrupt, dcache, local aperture, exception, performance, timer, MIP, GP, instruction pointer, and data-cache aperture fields.
- `CPWD` address blocks: `CH*`, `CHA*`, `CHI*`, `CHC*`, `GLARB*`, `GLARBA*`, `GLARBC*`, and `GLARBI*` arbitration, credit, burst, repeater clock-gating override, status, and DCC-related fields.
- Performance monitor blocks: low/high counter data and selector registers for `CPG`, `CPC`, `CPF`, `GRBM`, `GE1`, `GE2_DIST`, `GC_EA_CPWD`, `CHC`, `GLARBA`, `GLARBC`, plus latency-stat and draw-window selection fields.
- Beginning of the `RLC_SPM_*` streaming performance monitor and accumulator register fields.

## APIs and Macro Patterns

The public API in this chunk is the set of `#define` names. Consumers are expected to include this header together with GC 12.1.0 register offset headers and use the macros to compose, extract, or test 32-bit register values.

Common patterns:

- Full-width data/counter registers use shift `0x0` and mask `0xFFFFFFFFL`, for example low/high cycle, timer, instruction-retired, vendor/architecture IDs, interrupt data, GP data, counter low/high, and RLC SPM data RAM fields.
- Narrow control fields are paired as `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`; callers typically shift field values by `SHIFT` and apply `MASK`.
- Status bits are single-bit masks for busy, full, done, armed, overflow, pending, halt, active, reset, enable, clear, and complete states.
- Repeated indexed register families are expanded as separate macro names rather than parameterized macros, for example `CP_MES_DOORBELL_CONTROL1` through `6`, `CP_MES_GP0` through `GP9`, `CP_GFX_RS64_DC_APERTURE0` through `15`, and performance counter selectors `0` through `3`.

No type checking or range validation is present in the macros. Correct use depends on callers writing values that fit the documented mask width and using matching register offsets from the companion offset header.

## Control Flow

There is no runtime control flow in this chunk. The effective control flow is compile-time textual substitution:

1. A C source file includes this generated header.
2. Preprocessor symbols from this chunk become available.
3. Driver code uses the symbols in register read/modify/write sequences, polling loops, or bitfield extraction.

Hardware-level sequencing is implied by register semantics. For example, cache invalidation fields have request and completion bits, doorbell controls have enable/hit fields, quantum registers expose timer expiry and enable fields, arbiter/status registers expose busy/stall/full fields, and SPM accumulator status fields expose completion/overflow/armed/in-progress states.

## State Represented

Although this chunk stores no software state, it maps many hardware state surfaces:

- MES/MEC/GFX RS64 execution state: counters, timers, instruction-retired counters, machine ID registers, interrupt-pending bits, exception status fields, program counter/vector fields, GP scratch/register windows, local aperture mappings, and cache operation status.
- Queue and dispatch control state: MES process quantum duration/scale/enable/timer-expired fields and MES doorbell offset/enable/hit fields.
- Cache and memory aperture state: data-cache base controls include `VMID`, cache policy, and scope fields; local and instruction aperture registers include base/mask/aperture/scope/temporal fields; many GFX RS64 data-cache aperture slots expose base, mask, and control fields.
- CPWD arbitration and fabric state: request/return arbiter busy bits, memory burst masks and controls, request/data credit fields, client free delays, fine-grain clock-gating override bits, GL2 stalls, request tracker stalls, DCC error codes, and DCC compression control bits.
- Performance-monitor state: counter low/high registers, event selector fields, counter modes, SPM modes, sample enable/state, latency-stat selectors, draw-object/window selectors, and GRBM user-defined busy masks.
- RLC SPM state: ring base/size/read/write pointers, segment thresholds/sizes, global/SE mux select address/data, user data, accumulation data/control RAM accessors, offset fields, and the first part of accumulation status bits through `SwaAccumArmed`.

## Dependencies and Integration Points

This header depends on the normal C preprocessor and the include guard defined earlier in the file. The macros in this chunk are not useful by themselves without:

- The companion GC 12.1.0 offset header, which provides register addresses for these field masks.
- AMDGPU register access helpers/macros elsewhere in the driver tree that use shift/mask pairs for read-modify-write and field extraction.
- Hardware documentation or generated register metadata that defines legal field values, reset values, and side effects. This chunk only encodes bit positions and masks.

The chunk is part of a much larger generated file, so macro families continue from earlier and later chunks. Naming consistency with adjacent chunks is the main integration contract.

## Risks and Edge Cases

- Chunk starts mid-family: line 15127 contains `CP_MES_MCYCLE_LO__CYCLE_LO_MASK`, while the corresponding comment and `__SHIFT` definition are immediately before this range. A merged report must include the preceding chunk to capture the complete `CP_MES_MCYCLE_LO` pair.
- Chunk ends mid-register: `RLC_SPM_ACCUM_STATUS` continues after line 17748 with additional masks, including masks for fields whose shifts are visible here and later status bits such as rearm and abort fields. The next chunk is required for the complete status register definition.
- Generated spelling must be preserved exactly. Several names contain hardware-metadata spellings such as `UNALIGNED_INSTRUTCION`; correcting these would break consumers that use the generated identifiers.
- Mask widths are not self-validating. A caller can pass values that overflow a field unless driver-side helpers or call sites mask appropriately.
- Some fields are labeled `RESERVED` or `DEPRECATED`; using them outside documented hardware flows may be unsafe even though macros exist.
- Many status/control bits likely have write-one, sticky, clear-on-read, or hardware-owned semantics, but this header does not specify side effects. Callers must rely on register programming guides or established driver code.
- Repeated aperture and performance-counter blocks invite off-by-one or wrong-instance errors because the generated API exposes many nearly identical names.
- Some controls affect low-level scheduling, cache invalidation, clock gating, compression, and performance sampling. Incorrect bit composition can hang queues, misconfigure apertures, or corrupt performance data.

## Unresolved Cross-Chunk References

- Earlier chunk: completes `CP_MES_IC_OP_CNTL` and starts `CP_MES_MCYCLE_LO`; needed for the full beginning context of this chunk.
- Later chunk: completes `RLC_SPM_ACCUM_STATUS` and continues into `RLC_SPM_ACCUM_CTRL`; needed for the full RLC SPM accumulator state/control story.
- Companion offset/default headers are outside this chunk and are needed to map these bitfields to actual MMIO register addresses and reset values.
- Actual driver call sites are outside this generated header; this chunk does not reveal which fields are actively programmed, polled, or unused for GC 12.1.0 devices.
