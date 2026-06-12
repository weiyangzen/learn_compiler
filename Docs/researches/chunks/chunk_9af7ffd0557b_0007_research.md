# Chunk Research: chunk_9af7ffd0557b_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_sh_mask.h`
Line range: 14888-17391

## Scope

This chunk is part of a generated AMD GPU GC 10.1.0 register field header. It contains C preprocessor constants only: `*_SHIFT` bit positions and `*_MASK` bit masks for fields inside graphics, memory/address-decode, texture/cache, shader-program, and compute-dispatch registers. There are no functions, types, inline helpers, branches, loops, or runtime data structures in this line range.

The chunk starts in the middle of `GCEA_ADDRDEC1_ADDR_CFG_CS01`; earlier lines in the same register define the register comment and the first field shifts. It ends after `COMPUTE_USER_DATA_2`, while `COMPUTE_USER_DATA_3` and later user-data registers continue in the next chunk.

## APIs And Constants

The exported API surface is a large macro set consumed by AMDGPU and AMDKFD driver code that includes `gc/gc_10_1_0_sh_mask.h`. The macro naming convention is consistent:

- `<REGISTER>__<FIELD>__SHIFT` gives the least-significant bit index for a register field.
- `<REGISTER>__<FIELD>_MASK` gives the field mask in a 32-bit register value, usually with an `L` suffix.
- Full-width payload/data fields use `0xFFFFFFFFL`; small one-bit enables use single-bit masks; packed nibbles and small counters use contiguous subfield masks.

Major macro families visible in this chunk:

- `GCEA_ADDRDEC1_*`: address decoder field definitions for chip-select pairs and secondary chip-selects. These cover row, column, bank, bank-group, rank/memory routing, channel-bit, high-column enable, row-MSB inversion, and address-selection fields.
- `GCEA_IO_*`: IO read/write client-to-group maps, combine flush controls, group burst controls, priority age/queue/fixed/urgency controls, urgency masking, and priority quantization fields.
- `GCEA_SDP_*`: SDP arbitration, priority, credit, tag reserve, and VCC/VCD reserve fields.
- `TCP_*` and `TCI_*`: texture/cache block invalidation, status, control, credit, buffer-address hashing, EDC count, and TCI control/status fields.
- `SPI_SHADER_*`: shader processor register fields for PS, VS, GS, ES, HS, and LS stages, including program addresses, checksums, resource registers, user-data registers, request controls, preference-priority counters, and accumulator fields.
- `COMPUTE_*`: compute dispatch state, dimensions, thread counts, program address/resource registers, VMID, limits, static CU/thread management, restart coordinates, tracing, request controls, priority accumulators, relaunch payloads, restore addresses, and initial user-data registers.

## Control Flow

There is no executable control flow in this chunk. Its behavior is compile-time substitution by the C preprocessor. Runtime control flow exists in consumers that combine these masks and shifts with register read/write helpers, packet builders, queue setup, shader setup, or debug paths.

The logical ordering is hardware-register order rather than software execution order. Related register groups are laid out contiguously so that consumers can include the header and address individual bitfields by symbolic name.

## State Model

This chunk defines the shape of hardware state, not software-owned state. Each macro describes how a specific field is packed into a hardware register:

- GCEA address-decode state describes memory address mapping: bank groups, rows, columns, chip-select groups, rank/memory bits, channel bit placement, and row-MSB inversion controls.
- GCEA IO and SDP state describes arbitration and priority state for memory/IO request grouping, urgency, queueing, credits, reserves, and burst/flush behavior.
- TCP/TCI state describes texture/cache invalidation, busy status, control flags, cache crediting, buffer hashing, and error/count fields.
- SPI shader state describes per-stage shader program setup: code addresses, program resources, checksums, user-data SGPR payloads, scheduler/request behavior, and priority accounting.
- Compute state describes dispatch geometry, program resources, scratch/packet addresses, VMID, CU enable masks, temporary ring sizing, relaunch/restore controls, and per-dispatch user data.

The header does not enforce valid field values. Callers must shift, mask, and validate values according to hardware rules before programming registers.

## Dependencies

Direct dependencies in this chunk are limited to the C preprocessor and inclusion by other AMD driver files. Observed include users in this repository include:

- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v10_0.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gfx_v10.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v2_0.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/nv.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/mxgpu_nv.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v5_0.c`
- `sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_device_queue_manager_v10.c`
- `sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_mqd_manager_v10.c`
- `sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_packet_manager_v9.c`

The corresponding address/header definitions are expected in sibling GC 10.1.0 register headers, especially files that provide register offsets. These mask macros are normally paired with register-address macros and AMDGPU helper macros/functions that construct field values.

Similar macro names exist in other GC generation headers such as `gc_9_0_sh_mask.h`, `gc_10_3_0_sh_mask.h`, `gc_11_0_0_sh_mask.h`, and `gc_12_0_0_sh_mask.h`, so version-specific includes matter.

## Risks

- Because this is generated hardware interface data, a single wrong mask or shift silently programs the wrong hardware bits. The most sensitive groups in this chunk are address-decode, shader resource, compute dispatch, CU enable, and scratch/restore/relaunch fields.
- The chunk contains many repeated register families with stage or index suffixes. Copy/paste or generator mistakes can be hard to spot because neighboring definitions are intentionally similar.
- Consumers can misuse full-width fields such as shader user data, dispatch IDs, restart coordinates, and relaunch payloads if they assume narrower semantic limits than the hardware actually uses, or fail to reserve high control bits such as relaunch `IS_EVENT` and `IS_STATE`.
- Field masks in this header do not encode access permissions, reset values, side effects, or valid enumerations. Those constraints must come from hardware documentation or higher-level driver code.
- Cross-generation macro reuse is risky: identical names across GC versions may not imply identical semantics for every ASIC.

## Unresolved Cross-Chunk References

- Lines before 14888 contain the start of `GCEA_ADDRDEC1_ADDR_CFG_CS01`, including its comment and first field shifts. This chunk only sees the latter part of that register definition.
- Earlier chunks likely define GCEA address-mask/base-address registers that provide the broader context for the address decoder macros in this chunk.
- Later lines continue the `COMPUTE_USER_DATA_n` sequence after `COMPUTE_USER_DATA_2`; the full compute user-data register set is not visible here.
- Later chunks may define additional compute, wave, trap, or shader-control registers that complete the compute/shader programming model introduced here.
- This chunk references only mask/shift symbols. The register offset definitions and the runtime helpers that apply these macros are outside this file slice.
