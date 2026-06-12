# Chunk Research: chunk_7eb8af97d82f_0015

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_sh_mask.h`
Line range: 35067-36579

## Scope

This chunk is the final segment of a generated AMD GC 11.5.0 register bitfield mask header. It contains only C preprocessor `#define` constants for register field shifts and already-positioned masks. There are no functions, structs, enums, local includes, or executable statements in this line range.

The range starts in the middle of the `HW_LUT_UPDATE_STATUS` register definition, then defines the complete `secacind` address block visible here, a large `grtavfsind` RTAVFS register table from `RTAVFS_REG0` through `RTAVFS_REG194`, and the beginning/end of the `sqind` wave/debug register mask table. It reaches the header's closing `#endif`.

## APIs And Constants

The exported API is a macro namespace consumed by AMDGPU register access code. Each visible hardware field is represented with the conventional generated pair:

- `<REGISTER>__<FIELD>__SHIFT`, the low bit index for the field.
- `<REGISTER>__<FIELD>_MASK`, the field mask already shifted into register position.

The opening fragment completes most of `HW_LUT_UPDATE_STATUS`, with done/error/error-step fields for hardware update tables 1 through 5. Because the chunk starts at line 35067, the first two shift definitions for table 1 and part of table 2 are in the previous chunk, while the masks for all five tables are present here.

The `secacind` block is small:

- `SE_CAC_ID` defines `CAC_BLOCK_ID` and `CAC_SIGNAL_ID`.
- `SE_CAC_CNTL` defines a 16-bit `CAC_THRESHOLD`.

The `grtavfsind` block dominates the chunk and exports RTAVFS field masks for a voltage/frequency and CPO-control register bank:

- `RTAVFS_REG0` through `RTAVFS_REG4` define zone start/stop count pairs for zones 0 through 4.
- `RTAVFS_REG5` through `RTAVFS_REG14` define full-width zone enable masks split as `EN0` and `EN1` for zones 0 through 4.
- `RTAVFS_REG15` through `RTAVFS_REG18` define four VF points, each with a low 16-bit frequency count and high 16-bit voltage code.
- `RTAVFS_REG19` defines five guard-band zone fields packed into one word.
- `RTAVFS_REG20` through `RTAVFS_REG24` define per-zone CPO average divider fields 0 through 7, a final divider field, and reserved upper bits.
- `RTAVFS_REG25` through `RTAVFS_REG27` are full-width reserved registers.
- `RTAVFS_REG28` through `RTAVFS_REG30` define zone intercept fields.
- `RTAVFS_REG31` defines global CPO clock divider fields.
- `RTAVFS_REG32` through `RTAVFS_REG42` define RTAVFS FSM timing/count fields such as startup, reset CPOs, start CPOs, ripple counter completion, voltage ready, target voltage ready, stop CPOs, and wait-for-ack counts.
- `RTAVFS_REG43` through `RTAVFS_REG48` define PI/controller tuning and voltage-code controls: Kp/Ki values, binary search and hardware calibration selection, voltage regulator enable/override controls, PI anti-windup/shift/error controls, PI voltage min/max/error masks, and loop iteration/error thresholds.
- `RTAVFS_REG49` and `RTAVFS_REG50` define PSM measurement and averaging controls for VDD and VREG.
- `RTAVFS_REG51` through `RTAVFS_REG53` expose AVFS enable/update controls and PSM output values.
- `RTAVFS_REG54` through `RTAVFS_REG117` define CPO start/stop count pairs for CPO indices 0 through 63.
- `RTAVFS_REG118` and `RTAVFS_REG119` define full-width CPO enable bitmaps, together covering 64 CPOs.
- `RTAVFS_REG120` defines CPO average divider fields and a final divider field for the CPO table.
- `RTAVFS_REG121` exposes zone-in-use status bits and a high-nibble RTAVFS error code.
- `RTAVFS_REG122` through `RTAVFS_REG185` define ripple counter readback fields for CPO indices 0 through 63.
- `RTAVFS_REG186` and `RTAVFS_REG187` define target/current frequency count override values plus override-select bits.
- `RTAVFS_REG188` only exposes an upper reserved mask from bit 22 upward.
- `RTAVFS_REG189` defines PI and binary-search voltage-code readbacks plus VDD regulator status bits.
- `RTAVFS_REG190` defines control/debug fields such as ignore RLC request, ripple-counter output selection, run loop, save/restore CPO weights, and reset retention registers.
- `RTAVFS_REG191` defines stop-at-state debug controls for RTAVFS FSM milestones.
- `RTAVFS_REG192` defines scaled CPO count and final minimum CPO count.
- `RTAVFS_REG193` defines the RTAVFS FSM state field.
- `RTAVFS_REG194` defines a full-width ripple counter readback field.

The `sqind` block defines shader queue debug and wave-state register fields:

- `SQ_DEBUG_STS_LOCAL` reports local busy state, wave level, and busy subunits for SQ, IS, IB, arbiter, export, BR message, and VM.
- `SQ_DEBUG_CTRL_LOCAL` exposes an 8-bit unused field.
- `SQ_WAVE_ACTIVE` and `SQ_WAVE_VALID_AND_IDLE` expose 20-bit wave slot masks.
- `SQ_WAVE_MODE` defines floating-point mode, trap/exception enable, wave end, FP16 overflow, and disable-performance fields.
- `SQ_WAVE_STATUS` defines wave condition/status bits including SCC, SPI/user priority, privilege, trap and trace enables, export ready, EXEC/VCC zero, barrier/halt/trap state, validity, ECC, performance, OREO conflict, fatal halt, VGPR/LDS/export requirements, idle, and scratch enable.
- `SQ_WAVE_TRAPSTS` defines exception, save-context, illegal instruction, buffer out-of-bounds, host trap, wave start/end, performance snapshot, trap-after-instruction, and UTC error fields.
- `SQ_WAVE_GPR_ALLOC`, `SQ_WAVE_LDS_ALLOC`, `SQ_WAVE_IB_STS`, `SQ_WAVE_IB_STS2`, and `SQ_WAVE_IB_DBG1` define allocation and instruction-buffer/debug counters or mode bits.
- `SQ_WAVE_PC_LO` and `SQ_WAVE_PC_HI` define the low 32 bits and high 16 bits of the wave PC.
- `SQ_WAVE_FLUSH_IB`, `SQ_WAVE_FLAT_SCRATCH_LO`, `SQ_WAVE_FLAT_SCRATCH_HI`, `SQ_WAVE_TTMP0` through `SQ_WAVE_TTMP15`, `SQ_WAVE_M0`, `SQ_WAVE_EXEC_LO`, and `SQ_WAVE_EXEC_HI` define full-width data-style fields.
- `SQ_WAVE_HW_ID1` and `SQ_WAVE_HW_ID2` define hardware identity fields for wave, SIMD, WGP, shader array, shader engine, dispatch rate, queue, pipe, ME, state, workgroup, and VM.
- `SQ_WAVE_POPS_PACKER`, `SQ_WAVE_SCHED_MODE`, and `SQ_WAVE_SHADER_CYCLES` define POPS packer enable/id, dependency scheduling mode, and shader cycle count fields.

## Control Flow

There is no runtime control flow. The only flow is generated declaration order:

1. Finish the `HW_LUT_UPDATE_STATUS` field table that began before this chunk.
2. Enter `secacind` and define CAC ID/control bitfields.
3. Enter `grtavfsind` and emit a long RTAVFS register map in numeric register order.
4. Enter `sqind` and emit SQ debug/wave-state bitfields.
5. Close the header with `#endif`.

Downstream C code supplies all actual control flow by reading or writing hardware registers with the paired address macros and these field masks.

## State

This chunk does not allocate or mutate C state. Its compile-time state is the set of macro bindings introduced into any translation unit that includes the header.

The represented hardware state is substantial:

- `HW_LUT_UPDATE_STATUS` describes completion and error state for hardware LUT/table update operations.
- `SE_CAC_*` describes selected CAC block/signal IDs and threshold programming.
- `RTAVFS_REG*` describes adaptive voltage/frequency control state, including zone configuration, CPO enable/start/stop/ripple count state, PI loop coefficients, voltage-code overrides/readbacks, PSM measurement controls, FSM status, and debug stop controls.
- `SQ_*` describes SQ local debug state and per-wave architectural/debug state, including mode/status/trap flags, program counter, allocation state, wait counters, scratch state, hardware IDs, TTMP registers, M0, and EXEC mask.

Because the header only exposes bit positions, it does not indicate whether each field is read-only, write-only, read/write, write-one-to-clear, sticky, or side-effectful.

## Dependencies

These macros depend on the generated GC 11.5.0 hardware register specification. Correct use also depends on adjacent generated headers that provide register offsets and access paths. In this ASIC register family, `_sh_mask.h` field macros are typically paired with offset/address headers such as `*_d.h` or related generated register headers.

Consumers also depend on AMDGPU helper macros and register access functions outside this file, such as helpers that combine masks/shifts into register values and indirect accessors for address blocks like `secacind`, `grtavfsind`, and `sqind`. A repository search shows SQ wave registers such as `ixSQ_WAVE_STATUS`, `ixSQ_WAVE_PC_LO`, `ixSQ_WAVE_HW_ID1`, and `ixSQ_WAVE_TRAPSTS` are read by AMDGPU GFX debug/register-dump paths across several generations, including `gfx_v11_0.c`; this chunk supplies the field decode masks, not the reads themselves.

The meaning of many names is hardware-specific and not defined in this file. Examples include RTAVFS, CPO, PSM, PI, RLC, CAC, SQ, IB, WGP, SIMD, POPS, TTMP, EXEC, and OREO. Correct interpretation requires AMD GPU hardware documentation or surrounding driver code.

## Risks And Edge Cases

- The chunk starts mid-register. `HW_LUT_UPDATE_STATUS__UPDATE_TABLE_1_*__SHIFT` and part of table 2's shift definitions precede line 35067, so any chunk-local extraction of that register is incomplete.
- Reserved fields are exposed as normal masks, especially throughout the RTAVFS table. Register writes must preserve reserved bits unless hardware documentation explicitly requires otherwise.
- Full-width masks use `0xFFFFFFFFL`; parsers outside the kernel should treat these as unsigned 32-bit register masks and avoid signed-width assumptions.
- The RTAVFS block is highly repetitive. Off-by-one mistakes are easy when translating between register number and CPO index: start/stop count pairs appear for CPO0-CPO63 in `RTAVFS_REG54`-`RTAVFS_REG117`, while ripple count readbacks for CPO0-CPO63 appear in `RTAVFS_REG122`-`RTAVFS_REG185`.
- `RTAVFS_REG188` only defines a reserved field covering bits 22-31. The lower bits either belong to fields omitted by generation or are intentionally not named here; this cannot be resolved from the chunk alone.
- Several fields imply debug or control side effects, including RTAVFS run-loop, save/restore CPO weights, reset retention registers, stop-at-state controls, wave trap/status fields, and `SQ_WAVE_FLUSH_IB`. The header does not encode access semantics.
- `SQ_WAVE_PC_LO` and `SQ_WAVE_PC_HI` split the wave program counter across two registers; readers need a consistent sampling strategy if the wave can advance between reads.
- `SQ_WAVE_STATUS` for GC 11.5.0 includes fields not present in some older generated headers, such as `OREO_CONFLICT`, `NO_VGPRS`, `LDS_PARAM_READY`, `MUST_GS_ALLOC`, `IDLE`, and `SCRATCH_EN`. Cross-generation code must avoid assuming identical masks.
- Wave identity fields in `SQ_WAVE_HW_ID1`/`SQ_WAVE_HW_ID2` are packed with topology-dependent widths. Interpreting WGP, SA, SE, queue, pipe, ME, state, workgroup, and VM IDs requires the active ASIC topology and any harvesting configuration.

## Unresolved Cross-Chunk References

- The beginning of `HW_LUT_UPDATE_STATUS`, including earlier shift definitions, is in the preceding chunk.
- The corresponding register address/index macros for `HW_LUT_UPDATE_STATUS`, `SE_CAC_*`, `RTAVFS_REG*`, and `SQ_*` are outside this line range.
- The previous address block before `secacind` and the register group that owns `HW_LUT_UPDATE_STATUS` are not identifiable from this chunk alone.
- Accessor code for CAC, RTAVFS, SQ wave debug, and LUT update status is outside this chunk.
- Hardware access semantics for RTAVFS control/debug fields and SQ trap/flush/status fields are not present in this generated mask header.
- The file closes at line 36579, so no later chunk in this source file can add more definitions after `SQ_WAVE_EXEC_HI`; unresolved items require earlier chunks or paired generated headers.
