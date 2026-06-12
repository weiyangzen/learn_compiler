# Chunk Research: chunk_ff165443d5b2_0005

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_sh_mask.h`
Line range: 9642-12165

## Scope

This chunk is a generated AMD GC 9.0 ASIC register field mask header segment. It contains C preprocessor constants only: no functions, structs, executable statements, or runtime branches. The visible API is a large set of `#define` symbols naming bit shifts and bit masks for shader-program registers, compute dispatch/program registers, and command-processor registers.

The line range begins in the middle of the `SPI_SHADER_PGM_RSRC2_VS` register definition, with only its trailing mask macros visible. It then covers complete or mostly complete shader user-data/resource blocks for VS/GS/ES/HS/LS/common shader state, compute setup and program-resource state, the `gc_cppdec` command-processor address block, and the beginning of the `gc_cppdec2` command-processor scheduler/doorbell block. The range ends in the middle of `CP_SD_CNTL`: only shifts through `WD_EN` are inside this chunk; later shifts and all masks are outside the requested range.

Within these 2,524 lines, there are 2,139 `#define` macros: 1,070 `__SHIFT` macros and 1,069 `_MASK` macros. The one-shift excess is caused by the partial `CP_SD_CNTL` block at the end.

## APIs And Register Families

The exported API is the macro namespace consumed by AMDGPU GC register programming code. Each field normally appears as:

- `<REGISTER>__<FIELD>__SHIFT` for the least-significant bit position.
- `<REGISTER>__<FIELD>_MASK` for the field bit mask.

Major visible families:

- Shader-stage user data and program resources. The chunk includes `SPI_SHADER_USER_DATA_VS_0..31`, `SPI_SHADER_USER_DATA_ES_0..31`, `SPI_SHADER_USER_DATA_LS_0..31`, and `SPI_SHADER_USER_DATA_COMMON_0..31`, each exposing a full 32-bit `DATA` field. It also includes program address/resource macros for GS/ES/HS/LS, such as `SPI_SHADER_PGM_LO_*`, `SPI_SHADER_PGM_HI_*`, `SPI_SHADER_PGM_RSRC1_GS`, `SPI_SHADER_PGM_RSRC2_GS`, `SPI_SHADER_PGM_RSRC2_GS_VS`, `SPI_SHADER_PGM_RSRC3_GS`, `SPI_SHADER_PGM_RSRC1_HS`, `SPI_SHADER_PGM_RSRC2_HS`, and `SPI_SHADER_PGM_RSRC3_HS`.
- Shader resource-control fields. These encode VGPR/SGPR counts, priority, float mode, privilege/debug/IEEE modes, CU grouping, trap/exception enables, scratch enable, user SGPR counts, LDS size, VGPR component count fields, late allocation, CU enable masks, wave limits, SIMD disable masks, and low-lock thresholds.
- Compute dispatch registers. `COMPUTE_DISPATCH_INITIATOR` defines dispatch launch/control bits such as shader enable, partial thread-group enable, ordered append controls, thread-dimension use, order mode, L1 invalidation bits, restore, and a reserved bit. Dimension/start/restart registers (`COMPUTE_DIM_*`, `COMPUTE_START_*`, `COMPUTE_RESTART_*`) expose full-width coordinate fields.
- Compute program and execution resources. `COMPUTE_PGM_LO/HI`, dispatch packet and scratch base address registers, `COMPUTE_PGM_RSRC1`, `COMPUTE_PGM_RSRC2`, `COMPUTE_RESOURCE_LIMITS`, `COMPUTE_STATIC_THREAD_MGMT_SE0..3`, `COMPUTE_TMPRING_SIZE`, `COMPUTE_MISC_RESERVED`, `COMPUTE_RELAUNCH`, wave restore address registers, `COMPUTE_USER_DATA_0..15`, and `COMPUTE_NOWHERE` define fields for program location, scratch/user SGPR behavior, TGID/TID fields, LDS sizing, VMID, wave/thread-group limits, CU masks, temporary ring sizing, relaunch payload/type bits, and user data.
- `gc_cppdec` command-processor definitions. This address block starts at line 10460 and includes debug/DFY controls and data registers, EOP queue timing, CPC MGCG sync timing, CPC interrupt metadata, virtualization status, GFX error reporting, UTCL1 controls/errors/status, AQL/SMM status, ring-buffer bases/control/pointers, write-pointer polling addresses, interrupt enable/status masks for main CP rings and ME1/ME2 pipes, priority counters, fatal/error controls, VMID/preempt controls, context controls, instruction-cache base/op controls, memory sleep/power controls, ECC first-occurrence fields, and EDC configuration.
- Ring and doorbell state. The CP ring families include `CP_RB0_*`, generic `CP_RB_*`, `CP_RB1_*`, `CP_RB2_*`, `CP_RB_DOORBELL_CONTROL`, doorbell range registers, active/status bits, VMID mappings, write/read pointers, and scheduler-specific `CP_RB_DOORBELL_CONTROL_SCH_0..7` in `gc_cppdec2`.
- Interrupt-control/status repetitions. `CP_INT_CNTL`, `CP_INT_STATUS`, `CP_INT_CNTL_RING0..2`, `CP_INT_STATUS_RING0..2`, `CP_ME1_PIPE0..3_INT_CNTL/STATUS`, `CP_ME2_PIPE0..3_INT_CNTL/STATUS`, `CPC_INT_CNTL`, `CPC_INT_STATUS`, `CP_ME1_INT_STAT_DEBUG`, `CP_ME2_INT_STAT_DEBUG`, `CP_MEC1_F32_INT_DIS`, and `CP_MEC2_F32_INT_DIS` expose largely repeated bit layouts for ECC, GPF, WRM timeout, privilege, opcode, timestamp, reserved-bit, generic interrupt, queue, dequeue, SUA violation, and EDC events.
- `gc_cppdec2` scheduler/MQD/status definitions. This block starts at line 12030 and includes scheduler doorbell controls for eight queues, doorbell-clear fields, GFX MQD control/base address fields, ring-buffer status, CPG/CPC/CPF UTCL1 status fields, and the partial `CP_SD_CNTL` enable-field block.

## Control Flow

There is no runtime control flow. The file's effective flow is declarative:

1. Comment lines name a register or address block.
2. One or more `__SHIFT` macros define bit positions for that register's fields.
3. Matching `_MASK` macros usually define the corresponding bit ranges.
4. Repeated hardware instances are represented by repeated macro families, not by generated loops in this file.

The ordering is semantically useful for humans and generator validation: shader-stage definitions precede compute definitions; compute definitions precede `gc_cppdec`; `gc_cppdec2` follows after the CP VMID status block. Consumers do not execute this order, but duplicate macro names or missing companion masks/shifts would affect preprocessing globally.

## State

This header does not own mutable runtime state. It contributes compile-time symbolic state to every translation unit that includes it.

Important encoded state includes:

- Bit layout of shader resource registers, including counts and enables for SGPR/VGPR allocation, LDS size, scratch, trap, exception, CU and SIMD selection, and shader-stage-specific component counts.
- Full-width user-data fields for graphics shader stages and compute dispatch.
- Compute execution geometry and scheduling state: dispatch dimensions, starts, restarts, thread counts, resource limits, static CU masks per shader engine, temporary ring sizes, dispatch IDs, thread-group IDs, relaunch payloads, and wave restore addresses.
- Command-processor ring state: RB bases, buffer sizes, read/write pointers, poll addresses, active flags, VMID mappings, priorities, doorbell offsets/ranges/hit bits, and MQD base/control fields.
- Fault, error, and interrupt state layouts: GFX error source bits, UTCL1 fault/retry/PRT fields, ECC first-occurrence metadata, fatal-error controls, interrupt enables/statuses across CP/CPC/ME/MEC instances, and F32 interrupt disable masks.
- Power and clock gating controls for CP engines and memory sleep controls.

Because these symbols are global preprocessor names, any wrong field width, shift, or mask silently changes how all users pack, clear, or test the affected hardware register field.

## Dependencies

This chunk depends on surrounding generated-header context:

- The include guard, file-generation metadata, earlier GC register families, and the start of `SPI_SHADER_PGM_RSRC2_VS` are outside this chunk.
- The numeric register offsets are not defined here; companion offset headers such as `gc_9_0_offset.h` or related generated headers are needed to locate the registers in MMIO/index space.
- Consumers need AMDGPU register access helpers and hardware register base logic to combine offsets with these masks/shifts.
- Hardware semantics, reset values, access permissions, write-one-to-clear behavior, privilege requirements, and side effects are not encoded in this mask header.
- The repeated CP interrupt/ring families depend on external code knowing which ME, pipe, ring, queue, scheduler, or VMID instance is being programmed.

## Risks And Edge Cases

- The chunk starts at line 9642 with trailing `SPI_SHADER_PGM_RSRC2_VS` masks but not the corresponding register comment, early shifts, or early masks. A per-file merge must connect this tail to the previous chunk.
- The chunk ends at line 12165 inside `CP_SD_CNTL`. The remaining `CP_SD_CNTL` shifts and all masks are in the following chunk, so standalone consumers of this report should treat that register as incomplete here.
- Field widths vary heavily even where names repeat. For example, program high-address fields often expose only low 8 or 16 bits, while low-address and user-data fields are commonly full-width. Manual assumptions that all `*_HI` or `DATA` fields share a width are unsafe.
- Similar interrupt layouts are repeated across `CP_INT_*`, ring-specific `CP_INT_*_RING*`, pipe-specific `CP_ME*_PIPE*_INT_*`, and CPC-specific registers, but the field names are not perfectly identical. `GCNTX_BUSY` appears in `CP_INT_STATUS_RING0`, while nearby families use `CNTX_BUSY`; this may be intentional generated naming and should not be normalized by hand.
- Some visible comments name registers with no fields in this range, such as `GC_PRIV_MODE` and `CP_CPF_DEBUG`. These may be intentionally empty/reserved in the generated database or may have definitions in other chunks.
- Several fields are named `RESERVED`, `RESERVED1`, `RESERVED2`, etc. The masks make those bits addressable, but driver code should avoid relying on reserved behavior unless another hardware document or existing driver path requires it.
- Doorbell, VMID, preempt, interrupt, UTCL1, ECC, and fatal-error fields can affect scheduling, fault handling, or GPU recovery. Incorrect masks here would be high-impact because they can route, suppress, or misinterpret hardware events.

## Unresolved Cross-Chunk References

- Previous chunk: the beginning of `SPI_SHADER_PGM_RSRC2_VS`, including its comment and shift definitions, plus any address-block context immediately before line 9642.
- Previous chunks: include guard, generated-file provenance, earlier shader/graphics register families, and any macros that pair conceptually with this chunk's shader-stage definitions.
- Next chunk: the remainder of `CP_SD_CNTL`, including enable bits after `WD_EN` and the masks for the fields that begin here.
- Other generated headers: register offsets, base indices, and possibly enum/value definitions needed to use these field masks safely.
- Driver call sites: actual AMDGPU code that writes these registers and applies these masks is outside this chunk; this report cannot determine which fields are active on each GC 9.0 ASIC variant.
