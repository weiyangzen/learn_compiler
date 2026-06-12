# Chunk Research: chunk_59c11ddf9a4e_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_offset.h`  
Line range: 4986-7464

## Scope and Purpose

This chunk is a generated AMD GC 11.0.0 register-offset header segment. It contains only C preprocessor `#define` constants for register offsets and paired `_BASE_IDX` constants. There are no functions, structs, enums, executable statements, include directives, or include-guard logic visible in this line range.

The chunk begins in the tail of a prior `GUS` address block, enters a large `gc_gfxdec0` graphics-register decode block, covers several PF/VF and PF-only virtualization/power/debug decode blocks, covers a large `gc_gfxudec` user/data-facing graphics block, and ends just after the start of `gc_cprs64dec`. The visible range defines 1204 register-offset macros and 1203 `_BASE_IDX` macros; the final line defines `regCP_MES_SCRATCH_INDEX` without its paired `_BASE_IDX`, which must appear in the next chunk.

## APIs

The exported API is a macro namespace consumed by AMDGPU register-access code:

- Register offset macros follow `reg<REGISTER_NAME> 0xNNNN`. The numeric value is the register's offset within the address block's register space as generated for GC 11.0.0.
- Base-index macros follow `reg<REGISTER_NAME>_BASE_IDX 1`. In this chunk all visible paired base-index constants are `1`, which lets existing AMDGPU register helper macros select the correct base-address table entry for this generated block.
- Address-block comments provide the hardware register window context. They are not C APIs, but they are the only local metadata tying groups of `reg*` names to base addresses such as `gc_gfxdec0` at `0x28000`, `gc_gfxudec` at `0x30000`, and `gc_cprs64dec` at `0x32000`.

Visible register families include:

- Tail of a prior `GUS` block: DRAM/IO priority quantum controls, SDP arbitration/reserve/request controls, GUS misc/error/latency registers, L1 channel/subarray counters, and write-response FIFO control.
- `gc_gfxdec0`: DB depth/stencil state, PA scissor/viewport/window/clip state, CB color target state, SX/CB/DB/TA base addresses, VGT state and counters, GE/PA/VGT control registers, SPI shader interpolation/resource controls, SQ thread trace/debug/performance controls, and graphics context state registers.
- PF/VF windows: minimal CP/GRBM controls, PA VRS/binning/enhancement controls, and SQ runtime/debug/shader TBA/TMA controls.
- PF-only windows: CP debug/fetcher controls, CP HPD/ROQ status aliases, DIDT/EDC throttling controls, SPI debug/resource controls, TCP invalidate/debug controls, GDS restore controls, UTCL1/GCRD disable and credit controls, PMM/GCR controls, SEDC overrides, GC CAC/EDC/throttle/weight registers, and SPI per-CU resource reservation registers.
- `gc_gfxudec`: CP EOP/fence/stat counter registers, scratch registers, CP append/atomic/preop registers, CP DMA/register-memory wait/semaphore controls, CP queue/pipe status and control registers, additional PA/DB/TA/GDS/SPI user-visible state, occlusion counters, stream-output counters, GDS atomic/OA/GWS controls, and SPI attribute-ring/configuration controls.
- Start of `gc_cprs64dec`: CP MES program-counter, trap-vector aliases, control, pipe priority, header dump, interrupt enable, interrupt status, and scratch-index registers.

Some names intentionally alias the same offset. Visible examples include `regCP_HPD_MES_ROQ_OFFSETS` and `regCP_HPD_ROQ_OFFSETS` at `0x1821`, `regSCRATCH_REG_ATOMIC` and `regSCRATCH_REG_CMPSWAP_ATOMIC` at `0x2048`, `regCP_APPEND_DATA` and `regCP_APPEND_DATA_LO` at `0x205a`, and `regCP_MES_INTR_ROUTINE_START`/`regCP_MES_MTVEC_LO` plus their high-word variants at `0x2801`/`0x2802`. These aliases are part of the generated hardware naming surface, not duplicate C definitions of the same macro name.

## Control Flow

There is no runtime control flow in this chunk. The only behavior is compile-time substitution of register names with numeric constants.

The practical control flow exists in consumers outside this file. Driver code includes this header, selects a register macro, combines it with an access helper such as an MMIO read/write or packet register-write path, and the helper uses the offset plus `_BASE_IDX` to address the correct hardware register window. This chunk does not validate ordering, access permissions, context requirements, power state, or whether a register belongs to PF-only, PF/VF, privileged, or user-visible paths.

The address-block sequence in the file is data-like rather than executable. The comments group offsets by generated hardware decode block:

- Current chunk starts before a visible address-block header, so lines 4986-5147 are unresolved tail content from the previous chunk's block.
- `gc_gfxdec0` spans lines 5148-6189 in this chunk.
- Small PF/VF and PF-only blocks span lines 6190-6425.
- `gc_pfonly_gccacdec` spans lines 6426-6775.
- `gc_pfonly2_spidec` spans lines 6776-6843.
- `gc_gfxudec` spans lines 6844-7431.
- `gc_cprs64dec` begins at line 7432 and continues beyond the requested range.

## State and Data Model

This chunk does not allocate or mutate C state. Its state model is a generated map from symbolic register names to hardware offsets.

Each logical register normally has two macros: the offset and a `_BASE_IDX`. Consumers need both pieces when using AMDGPU's generated register-access helpers. The offset alone identifies the register within the ASIC register namespace; `_BASE_IDX` selects the base aperture used by generated access macros and base-address tables.

The register data model is heterogeneous because it covers many GPU subsystems:

- Graphics pipeline state registers expose DB/CB/PA/VGT/SPI/SQ controls and counters for render targets, depth/stencil, scissor/viewports, primitive assembly, shader processor setup, thread trace, and performance statistics.
- Queue, fence, wait, semaphore, DMA, and append registers in the `CP` family model command processor state and synchronization interfaces.
- `GDS` registers model global data share direct reads/writes, burst operations, atomics, GWS resources, ordered append, stream-output counters, and primitive counters.
- `GC_CAC`, `SE*_CAC`, `EDC`, `PCC`, `PWRBRK`, and `DIDT` registers model clock/power/current accounting, throttling, hysteresis, and stall-pattern configuration.
- PF/VF and PF-only blocks signal virtualization boundaries. Their names indicate that some offsets are meant for physical-function-only control paths while others are exposed in PF/VF contexts.

The generated header does not include bit masks or field shifts. Those usually live in sibling `*_sh_mask.h` headers. Code that needs to compose field values must combine this offset header with the corresponding shift/mask header or with packet/register helper definitions elsewhere.

## Dependencies

Direct dependencies are limited to the C preprocessor. The chunk does not include other headers and does not reference C types, functions, variables, or macros defined elsewhere.

Important external dependencies are implicit:

- AMDGPU register-access helpers depend on the `reg*` and `reg*_BASE_IDX` naming convention used across generated ASIC register headers.
- Sibling generated headers for GC 11.0.0, especially shift/mask headers, provide field-level definitions for many of these offset-only registers.
- Driver source under `drivers/gpu/drm/amd/amdgpu/` and related AMD display/PM/debug code may include this header directly or indirectly through generation-specific register header aggregators.
- Hardware/firmware contracts define which registers are readable, writable, privileged, indexed, shadowed, context-switched, or safe to access during suspend, reset, virtualization, and runtime power-management states.

The comments naming address blocks and base addresses are generated metadata. They must remain synchronized with the register-offset values and any base-address table used by the AMDGPU access layer.

## Risks and Edge Cases

The main risk is hardware ABI drift. These constants encode GC 11.0.0 register addresses directly; an incorrect offset or base index can make driver code read or write the wrong register. Failures could appear as GPU hangs, rendering corruption, failed queue scheduling, broken fences, bad power throttling, debug-register side effects, or virtualization isolation problems.

Aliases require careful handling in search, documentation, and code generation. Two symbolic names may intentionally target the same register offset for compatibility or semantic clarity. A naive duplicate-offset checker could flag valid aliases, while a broad rename could accidentally break a caller that depends on a particular semantic alias.

Privilege boundaries are visible in names but not enforced by the header. Registers under `gc_pfonly_*` should not be treated as generally safe in virtualized or guest contexts simply because the macro is visible to C code. Conversely, PF/VF-labelled blocks need consumer-side policy to determine legal access.

Many registers control synchronization, queues, memory access, performance counters, throttling, and debug/trap behavior. The header cannot prevent writes at unsafe times. Consumers must coordinate with GPU reset, clock/power gating, firmware ownership, ring quiescence, and command processor state.

The range has several chunk-boundary hazards. It starts mid-block before the visible `gc_gfxdec0` header and ends mid-`gc_cprs64dec` after an unpaired offset macro. Any complete per-file report must merge adjacent chunks before making whole-file claims about include guards, complete block boundaries, or total register coverage.

## Unresolved Cross-Chunk References

- Lines before 4986 contain the beginning of the current `GUS` address block and any macros immediately preceding `regGUS_IO_RD_PRI_QUANT1_PRI2`. The base-address comment for this tail section is not visible in this chunk.
- The full `gc_gfxdec0` block begins at line 5148 here, but its semantic field definitions are not present; related `*_sh_mask.h` chunks are needed to understand individual bitfields.
- The final visible macro, `regCP_MES_SCRATCH_INDEX`, lacks its `_BASE_IDX` partner in this chunk. The rest of `gc_cprs64dec` continues after line 7464.
- Consumer call sites that use these offsets are not visible here. Access safety, register programming order, and PF/VF policy must be resolved from AMDGPU source files and register helper layers in other chunks.
- The full file's include guard, license/header comments, prior address blocks, later address blocks, and closing `#endif` are outside this chunk.
