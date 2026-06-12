# Chunk Research: chunk_3d5e606052d8_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_sh_mask.h`
Line range: 11978-14509

## Scope

This chunk is a generated AMD GC 9.4.3 register shift/mask header slice. It contains preprocessor constants only; there are no C functions, structs, variables, inline helpers, or executable statements. The API surface is the macro namespace used by AMDGPU register programming code to pack and unpack MMIO register fields.

The range starts in the tail of `TCC_CTRL2`, containing only the last five mask macros for fields whose shifts are above this chunk. It then covers TCC/TCA/TCX cache, DSM, clock-gating, soft-reset, and ECC status fields; transitions into `addressBlock: xcd0_gc_shdec` for graphics shader and compute dispatch registers; then transitions into `addressBlock: xcd0_gc_cppdec` for command processor, ring buffer, interrupt, UTCL1, ECC, power, debug, and queue polling registers. It ends inside `CP_ME1_PIPE1_INT_CNTL`, after the first three mask definitions, with the remaining masks in the following chunk.

## APIs And Data Defined

- Defines 2,138 `#define` macros in this line range: 1,069 `__SHIFT` macros and 1,069 `_MASK` macros across 389 visible register groups. The even count is a range artifact; the leading `TCC_CTRL2` and trailing `CP_ME1_PIPE1_INT_CNTL` register sections are incomplete.
- Continues `TCC_CTRL2` masks for TCC/EA repeater fine-grain clock-gating disable fields, early write return on writeback, and 64K/2M/1G/1T hash enable.
- Defines TCC DSM/error-injection controls: `TCC_DSM_CNTL`, `TCC_DSM_CNTLA`, `TCC_DSM_CNTL2`, `TCC_DSM_CNTL2A`, `TCC_DSM_CNTL2B`, and `TCC_DSM_CNTL3` fields for cache data, dirty banks, tag arrays, in-use tracking, source/atomic/write/return/latency FIFOs, error injection, inject delay, irritator data selection, single-write behavior, early write return, and return-buffer bubble thresholds.
- Defines TCC maintenance controls `TCC_WBINVL2` and `TCC_SOFT_RESET`.
- Defines TCA and TCX control/DSM fields: `TCA_CTRL`, `TCA_BURST_MASK`, `TCA_BURST_CTRL`, `TCA_DSM_CNTL`, `TCA_DSM_CNTL2`, `TCX_CTRL`, `TCX_DSM_CNTL`, and `TCX_DSM_CNTL2`, covering queue thresholds, credit controls, clock-gating disables, burst client enables/disables, SED irritator selection, and SED error injection.
- Defines TCA/TCX/TCC correctable and uncorrectable error status low/high registers. These expose valid flags, address fields, memory IDs, ECC/parity indicators, error-info payloads, UE/CE/FED counters, and poison indicators.
- In `xcd0_gc_shdec`, defines shader program and user-data register fields for PS, VS, GS/ES, HS/LS, and common shader stages. These include program base low/high words, `PGM_RSRC1/2/3/4` resource fields, late allocation, user-data address registers, and 32 user-data payload registers for PS, VS, ES, LS, and common namespaces.
- Defines compute dispatch state: dispatch initiator flags, dimensions, starts, full/partial thread counts, pipeline/perfcount enables, program base, dispatch packet address, scratch base, `COMPUTE_PGM_RSRC1/2/3`, VMID, resource limits, static thread management per SE, temporary ring size, restart coordinates, thread trace enable, dispatch/threadgroup IDs, relaunch payload/state bits, wave restore address, TG chunk size, shader checksum, 16 compute user-data registers, dispatch end, and nowhere sink register.
- In `xcd0_gc_cppdec`, defines CP DFY test/control/status/address/data/cmd fields, EOP queue wait timing, CPC MGCG sync timing, CPC interrupt info/address/PASID, virtual status, and broad `CP_GFX_ERROR` bitfields for EDC, SUA, UTCL1, TC, DMA, fetcher, and CE init errors.
- Defines command processor UTCL1 controls and errors for CPG, CPC, and CPF, including XNACK retry timers, VMID reset/drop/invalidate/fragment limit controls, snoop/permission/MTYPE/no-execute controls, and halt-on-error status.
- Defines CP ring-buffer programming fields for RB0/RB/RB1/RB2 base, control, read-pointer write and address, buffer-size masks, write-pointer polling address, write pointers, active status, VMID assignment, priority counters, per-ring priority, and CP/MEC doorbell ranges/control.
- Defines CP interrupt control and status fields globally and for rings 0-2, plus `CP_ME1_PIPE0_INT_CNTL` and the beginning of `CP_ME1_PIPE1_INT_CNTL`. These cover VM doorbell writes, ECC, GPF, WRM timeout, busy/empty/idle, privileged instruction/register, opcode, timestamp, reserved-bit, generic, query status, dequeue request, and SUA violation interrupt enables/status bits.
- Defines F32 interrupt fields for ME, PFP, CE, MEC1, and MEC2; CP fatal error bits; power and memory sleep controls; ECC first-occurrence fields; GB EDC mode fields; CP/CPF/CPC debug fields; CPC debug queue-switch counters; and PQ write-pointer polling control.

## Control Flow

There is no direct control flow in this chunk. All behavior is implicit through macro expansion in code that includes this header.

At runtime, AMDGPU code combines these shift/mask constants with companion register address definitions and register access helpers. Writers pack field values into MMIO register words, and readers extract status fields from MMIO readbacks. Shader setup paths use the `SPI_SHADER_*` and `COMPUTE_*` constants to program stage resources, user SGPR mappings, program addresses, wave/CU limits, scratch/LDS use, and dispatch dimensions. Command processor paths use the `CP_*` constants to initialize rings, doorbells, interrupts, VMIDs, UTCL1 behavior, error handling, debug controls, and power-management settings. Cache and ECC paths use `TCC_*`, `TCA_*`, and `TCX_*` constants for DSM/error-injection setup, status decode, and cache-control operations.

## State And Data Effects

- The chunk declares no memory and mutates no C state by itself.
- These constants indirectly affect GPU hardware state whenever consumed by register accessor macros. A wrong shift or mask can silently program the wrong register bits while still compiling cleanly.
- Several registers represent stateful control points: soft reset, writeback invalidation, clock-gating disables, burst masks, SED/ECC injection enables, UTCL1 invalidate/drop/reset controls, ring-buffer enable/read-pointer behavior, doorbell enable/hit/drop controls, interrupt enables, fatal-error controls, debug overrides, and memory sleep/power controls.
- Several registers represent hardware status or diagnostics: UE/CE error status, CP graphics errors, UTCL1 error halt status, CP interrupt status, ring active status, DFY status, ECC first occurrence, F32 interrupts, debug counters, and PQ polling active state.
- Address-bearing fields are split across low/high registers or masked/aligned fields. Examples include shader program bases, dispatch packet addresses, scratch bases, wave restore addresses, CP DFY addresses, CPC interrupt addresses, ring-buffer bases, read-pointer addresses, write-pointer poll addresses, and doorbell ranges.
- Repeated register families are semantically distinct despite similar layouts. Examples include PS/VS/GS/ES/HS/LS shader user-data blocks, SE0-SE3 static thread management, ring 0-2 interrupt controls/status, RB/RB0/RB1/RB2 ring-buffer registers, CPG/CPC/CPF UTCL1 controls, and ME/PFP/CE/MEC F32 interrupt registers.

## Dependencies

- Depends on companion GC 9.4.3 register offset headers for the actual MMIO addresses corresponding to these register names.
- Depends on AMDGPU register helper macros and generated register tables that expect the `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` naming convention.
- Depends on higher-level AMDGPU graphics, compute, command processor, VM, interrupt, power, and error-handling code for legal field values and sequencing.
- Depends on the hardware register database that generated this file. This header does not encode reset values, access permissions, write-one-clear semantics, legal enum names, side effects, or required ordering.
- Shader and compute fields depend on compiler/runtime metadata for SGPR/VGPR counts, user SGPR layout, scratch/LDS sizes, trap/exception configuration, CU masks, dispatch dimensions, and program addresses.
- Ring and doorbell fields depend on kernel queue/ring allocation code, VMID assignment, PASID handling, write-pointer polling memory, and interrupt routing outside this chunk.

## Risks And Invariants

- This is hardware ABI data. Manual edits are high risk because malformed constants can cause shader launch failures, hangs, bad memory accesses, missed interrupts, broken ring submission, invalid VM behavior, incorrect ECC reporting, or power/debug side effects.
- Complete register sections should preserve one shift and one mask per field. This chunk itself begins and ends inside logical sections, so local completeness checks must account for boundary artifacts.
- Full-width masks such as `0xFFFFFFFFL` and high-bit masks such as `0x80000000L` require unsigned-width-safe packing and comparisons in consumers.
- Fields named `ENABLE`, `DISABLE`, `RESET`, `INVALIDATE`, `DROP`, `HALT`, `INT_ENABLE`, `INT_STAT`, `ERROR`, `FATAL`, `POISON`, `BYPASS`, `FORCE`, `ACK`, `ACTIVE`, and `HIT` are behaviorally sensitive and may trigger side effects or alter error/interrupt handling.
- Low/high address pairs and aligned address masks must be matched correctly. Mixing shader stage program bases, dispatch packet/scratch addresses, ring-buffer bases, read-pointer addresses, and doorbell ranges can redirect hardware to the wrong memory.
- Repeated shader-stage fields are similar but not identical. For example, PS/VS/GS/HS `PGM_RSRC*` fields have stage-specific CU, VGPR component, LDS, exception, and stream-out controls; consumers must not assume all stages share one packed layout.
- Repeated CP interrupt status/control families are similar but not identical; global CP status uses `CNTX_BUSY`, while ring status uses `GCNTX_BUSY` in the visible ring-specific status sections.

## Unresolved Cross-Chunk References

- Lines before 11978 contain the start of `TCC_CTRL2`, including the shift definitions and earlier masks for the register whose final masks appear at this chunk start.
- Lines after 14509 contain the rest of `CP_ME1_PIPE1_INT_CNTL` masks and likely subsequent ME1 pipe interrupt-control sections.
- Companion register address definitions are outside this chunk and must be resolved from the matching GC 9.4.3 offset headers.
- Driver call sites that consume these constants are outside this chunk, so exact programming sequences for cache DSM/error injection, ECC handling, shader stage setup, compute dispatch, ring initialization, doorbell setup, interrupt enable/status handling, UTCL1 setup, and CP debug/power controls remain cross-file dependencies.
- Legal enum values, reset defaults, write-clear behavior, and hardware sequencing constraints are not visible here and must be obtained from AMDGPU code, generated metadata, or hardware documentation.
