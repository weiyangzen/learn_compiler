# Chunk Research: chunk_cc801b25565e_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_sh_mask.h`
Line range: 12293-14940

## Scope

This chunk is a generated-style slice of the AMD GC 11.0.0 register shift/mask header. It defines C preprocessor constants only: each hardware register field is exposed as a `__SHIFT` macro and a positioned `_MASK` macro. There are no functions, structs, enums, executable statements, mutable objects, includes, or conditionals in this range.

The requested range contains 2,070 `#define` lines: 1,035 shift macros and 1,035 mask macros. It starts at a complete `GCVM_INVALIDATE_ENG10_REQ` block and ends at a complete `SH_RESERVED_REG1` block, immediately before the next address block (`gc_cppdec`) begins.

## APIs And Data Defined

The exported API surface is the generated macro naming convention:

- `<REGISTER>__<FIELD>__SHIFT`: bit offset for a field in a 32-bit register value.
- `<REGISTER>__<FIELD>_MASK`: already-positioned bit mask for the same field.

Major register families visible in this chunk:

- `GCVM_INVALIDATE_ENG10_REQ` through `GCVM_INVALIDATE_ENG17_REQ`: per-engine VM invalidate request fields for per-VMID invalidation, flush type, L2 PTE/PDE invalidation, L1 PTE invalidation, protection-fault address status clearing, request logging, and 4K-only invalidation.
- `GCVM_INVALIDATE_ENG0_ACK` through `GCVM_INVALIDATE_ENG17_ACK`: per-engine invalidate acknowledgement and semaphore fields.
- `GCVM_INVALIDATE_ENG0_ADDR_RANGE_*` through `GCVM_INVALIDATE_ENG17_ADDR_RANGE_*`: low/high logical page address range fields used with invalidation requests.
- `GCVM_CONTEXT0` through `GCVM_CONTEXT15` page table base, start, and end address fields, split into `LO32` and `HI32` registers.
- `GCVM_L2_PER_PFVF_PTE_CACHE_FRAGMENT_SIZES` and per-context variants `GCVM_L2_CONTEXT0` through `GCVM_L2_CONTEXT15`: small-page/big-page PTE cache fragment sizing and bank selection.
- `GCVML2_*`, `GCMC_VM_L2_*`, and `GCUTCL2_*` performance counter registers: counter low/high readbacks, select registers, compare modes/values, per-counter config, result controls, enable/clear, trigger, and stop-on-saturate fields.
- `GCMC_VM_FB_SIZE_OFFSET_VF0` through `VF15`: virtual-function frame-buffer size and offset fields for SR-IOV-style partitioning.
- `GCUTCL2_TRANSLATION_BYPASS_BY_VMID`, `GCUTC_GPUVA_VMID_TRANSLATION_ASSIST_CNTL`, and `GCUTC_TRANSLATION_FAULT_CNTL0/1`: translation bypass/GPA-mode VMID masks, translation assist enable, and default physical page attributes for translation faults.
- `GCMC_VM_MARC_*`: 16 repeated MARC base, relocation, length, and PF/VF mapping register groups. Low registers generally carry page-aligned low address fields; relocation low registers also include enable and readonly bits.
- `SPI_SHADER_*_PS`, `SPI_SHADER_*_GS`, `SPI_SHADER_*_HS`, and LS/ES paired program-address blocks: shader program address, checksum, resource, user-data, request-control, user-accumulator, meshlet, and merged-stage fields for pixel, geometry, and hull/local shader paths.
- `COMPUTE_*`: compute dispatch initiation, dispatch dimensions and starts, thread counts, statistics/perf enable, program and packet/scratch addresses, program resources, VMID, resource limits, CU destination/static-thread controls for SE0-SE7, restart coordinates, tracing, dispatch IDs, request control, relaunch/restore fields, user data, and dispatch tunnel/end placeholders.
- `SH_RESERVED_REG0` and `SH_RESERVED_REG1`: full-width reserved shader register data fields.

Address-block comments divide the slice into VM/L2-related definitions, performance counter blocks (`gc_gcvml2perfddec`, `gc_gcvml2prdec`, `gc_gcvml2perfsdec`, `gc_gcvml2pldec`), shared hypervisor/PSP-facing VM blocks, and the shader block (`gc_shdec`).

## Control Flow

There is no runtime control flow in this chunk. The only ordering is the hardware-register database order:

1. Complete GCVM invalidation request/ack/range definitions.
2. Define per-context VM page table address and L2 PTE-cache fragment controls.
3. Define GCVM/GCMC/GCUTCL2 performance counter readout, selection, compare, config, and result-control fields.
4. Define per-VF frame-buffer layout, translation-bypass/assist/fault-default controls, and MARC base/relocation/length/PF-VF mapping fields.
5. Define shader-stage and compute-dispatch field layouts.

Actual sequencing for VM invalidation, page-table programming, perf-counter collection, shader program setup, compute dispatch, polling, interrupts, and locking lives in consumer AMDGPU code. This header only supplies constants used to compose and decode register values.

## State And Data Effects

The chunk has no direct state effects. It performs no hardware access, allocation, synchronization, or mutation.

The constants indirectly represent hardware state domains:

- VM invalidate state: per-engine request bits, acknowledgement bits, semaphores, and address ranges.
- VM context state: per-VMID/context page-table base/start/end and PTE-cache fragment configuration.
- Virtualization and address remap state: VF frame-buffer sizes/offsets, translation bypass/GPA VMID selection, MARC enable/readonly/relocation/length/mapping fields, and default translation-fault physical page attributes.
- Performance monitoring state: counter selection, modes, compare values, high/low readback, global result controls, enables, clears, triggers, and saturation behavior.
- Shader and compute state: program addresses, program resource descriptors, register counts, LDS/scratch/user SGPR controls, exception/trap/image flags, CU enable masks, dispatch geometry, VMID, resource limits, restart/relaunch metadata, and user-data payload registers.

Because these are generated bitfield constants, the behavioral impact is entirely downstream: a wrong shift/mask here can silently corrupt a read/modify/write operation against GC 11.0.0 hardware.

## Dependencies

- The paired offset header `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_offset.h` is required to map these field definitions to MMIO register addresses.
- AMDGPU register helpers and generated register-list macros consume the symbols here for field packing/unpacking; this chunk does not show those consumers.
- The definitions are derived from AMD's hardware register database. Local inspection can verify structural consistency, but not the silicon truth of the field assignments.
- The VM, PSP/hypervisor, shader, compute, and performance-counter driver code outside this header provides access semantics such as read-only, write-one-to-clear, shadowed updates, required delays, and polling rules.
- Adjacent chunks of this same header define repeated families that begin before this range and continue after it, so whole-file analysis is needed for complete generated-block coverage.

## Risks And Invariants

- Shift/mask pairs must stay synchronized. The chunk is balanced, but any mismatch would produce wrong field packing while still compiling cleanly.
- Several repeated blocks differ only by engine, VM context, VF, MARC slot, shader stage, or shader engine number. Instance-number copy errors are plausible and hard to detect visually.
- Full-width masks (`0xFFFFFFFFL`) and high-bit masks (`0x80000000L`, `0xFFFF0000L`, etc.) require unsigned-width-safe use in consumers to avoid sign-extension or truncation issues.
- Page-address fields are split across low/high registers and often omit low alignment bits, for example MARC low fields start at bit 12 and GCVM invalidate low ranges carry `S_BIT` plus `LOGI_PAGE_ADDR_RANGE_LO31`. Consumers must preserve the documented address granularity.
- VM invalidation fields interact with hardware ordering. This header exposes request, acknowledgement, semaphore, and range fields but does not encode when software must flush, poll, or wait before reusing page-table state.
- Translation-bypass, GPA-mode, default fault-page, VF frame-buffer, and MARC mapping fields are security-sensitive virtualization controls. Incorrect field composition can expose memory, bypass translation unexpectedly, or misroute PF/VF access.
- Perf-counter control fields include clear, enable, trigger, compare, and saturation behavior. The header does not distinguish pulse-style control bits from persistent config bits.
- Shader resource fields encode ABI-sensitive program properties such as SGPR/VGPR counts, LDS size, scratch enable, exception enable, trap presence, WGP mode, FP mode, and user-SGPR counts. Incorrect packing can break shader launch or fault isolation.
- Reserved fields are still part of the generated interface. Consumers should avoid assigning meaning beyond the generated names and hardware documentation.

## Unresolved Cross-Chunk References

- `GCVM_INVALIDATE_ENG0_REQ` through `GCVM_INVALIDATE_ENG9_REQ` are immediately before this chunk; this range starts with engine 10 request definitions but later includes ACK/range definitions for engines 0-17.
- File-level include guards, license text, and earlier GCVM/L2 register families are outside the requested range.
- The next address block, `gc_cppdec`, begins after line 14940 with CP/CPC graphics-command-processor fields; it is not part of this report.
- Runtime users of these macros are not visible here. Correct programming order for VM invalidation, page-table updates, virtualization setup, performance counters, shader stage setup, and compute dispatch must be recovered from AMDGPU GC/GFX/HSA/KFD consumer code and hardware documentation.
- Offset-to-field alignment against `gc_11_0_0_offset.h` is unresolved in this chunk-only view.
