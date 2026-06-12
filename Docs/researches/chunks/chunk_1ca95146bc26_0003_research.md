# Chunk Research: chunk_1ca95146bc26_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_offset.h`
Line range: 4976-7442

## Scope

This chunk is a generated AMDGPU GC 10.1.0 register-offset header section. It defines preprocessor constants for memory-mapped register names and companion `_BASE_IDX` selectors. There is no executable C logic; the API surface is the macro namespace consumed by AMDGPU register access helpers and by generated mask/shift headers.

The range starts in the middle of a CP/CPC DDID alias pair and continues through command processor, SPI, HPD/HQD, DIDT/CAC, TCP, GDS, graphics context, color/depth, primitive assembly, shader interpolation, scratch, coherency, DMA, RLC, GRBM, and early VGT UMD register offsets.

## APIs Defined In This Chunk

- Each register is exposed as `#define mm<REGISTER_NAME> <offset>`.
- Each visible register normally has a paired `#define mm<REGISTER_NAME>_BASE_IDX <index>`.
- Register offsets are not full byte addresses by themselves. The `_BASE_IDX` value selects the base address block used by AMDGPU register macros.
- The chunk contains 1,217 register-name macros and 1,218 `_BASE_IDX` macros. The extra base-index macro is because line 4976 belongs to `mmCPC_DDID_BASE_ADDR_LO`, whose register offset is on line 4975 outside this chunk.
- `_BASE_IDX` values are `0` through line 5724, then switch to `1` starting with `mmDB_RENDER_CONTROL_BASE_IDX` at line 5730.

Visible address-block comments partition the table:

- `gc_spipdec`, base address `0xc700`, starts at lines 5171-5172 and contains SPI arbitration, wave debug/trap, compute queue reset, and CU resource-reserve registers.
- `gc_cpphqddec`, base address `0xc800`, starts at lines 5289-5290 and contains compute/HPD/HQD queue descriptor, pointer, doorbell, IB, scheduler, dequeue, and atomic/GDS state registers.
- `gc_didtdec`, base address `0xca00`, starts at lines 5437-5438 and exposes DIDT indirect index/data/autoincrement registers.
- `gc_gccacdec`, base address `0xca10`, starts at lines 5447-5448 and exposes GC CAC, DIDT throttle, EDC, power, and CAC indirect registers.
- `gc_tcpdec`, base address `0xca80`, starts at lines 5499-5500 and exposes TCP watchpoint, control, UTCL0, and performance filter registers.
- `gc_gdspdec`, base address `0xcc00`, starts at lines 5541-5542 and exposes GDS VMID, GWS, OA, reset, enhancement, and context-switch counter registers.
- `gc_gfxdec0`, base address `0x28000`, starts at lines 5727-5728 and contains base-index-1 DB/PA/CB/SPI/SX/VGT graphics context registers.
- `gc_gfxudec`, base address `0x30000`, starts at lines 7011-7012 and contains base-index-1 CP counters, doorbells, scratch, append, atomic, semaphore, DMA, coherency, IB, command buffer, metadata, RLC, GRBM, and VGT UMD offsets.

## Register Groups

The opening CP/CPC continuation covers DDID base/cntl aliases, GFX DDID counters and pointers, HPD status/control and OSPRE fence data, GFX HQD/MQD state, CE HQD state, DMA watchpoint registers, job tracking status, ring-buffer active/status registers, RCIU CAM access, UTCL1 status, soft reset, and CPC graphics control.

The SPI block defines scheduling and debug controls: arbitration priority/cycles, WCL pipe percentages for graphics/HP3D/CS0-CS7, wave debug trap controls and data, compute queue reset, and per-CU resource reserve and reserve-enable registers for CU0-CU15.

The HPD/HQD block defines queue programming offsets for compute queues: HPD/MES ROQ offsets, UTCL1 error reporting, MQD base addresses, HQD active/VMID/priority/quantum/PQ/IB/control/status/timer/dequeue fields, context save/restore addresses, doorbells, EOP/rptr reporting, scheduler status/control aliases, and GDS/atomic/preop fields.

The DIDT/CAC/TCP/GDS blocks expose indirect register access, throttling/power/EDC controls, TCP watchpoints/perf filters, and GDS partitioning. The GDS subrange has repetitive VMID0-VMID15 base/size registers, GWS VMID registers, OA VMID registers, reset masks, and shader-stage context-switch counters.

The `gc_gfxdec0` section defines many graphics pipeline context registers under base index `1`: DB render/depth/stencil/HTILE state, PA scissor/window/viewport/clip state, CB target/blend/color state, VGT draw and tessellation state, SPI pixel shader input/interpolation state, SX blend optimization state, and repeated color target descriptors for CB_COLOR0-CB_COLOR7 including base, pitch, slice, view, info, attrib, DCC, CMASK, FMASK, clear words, and extension registers.

The `gc_gfxudec` section defines user/config-facing CP and VGT registers under base index `1`: EOP/stream-out fences, primitive/stat counters, doorbells, scratch registers, append data/fence state, ME/PFP atomic preop state, semaphore/wait registers, CP DMA controls and addresses, coherency controls, IB offsets/preambles, CE/IB/ST/DB command buffer base and size registers, completion status, metadata bases, indirect draw/dispatch addresses, index base/type, GDS backup address, sample status, RLC GPM counters, `mmGRBM_GFX_INDEX`, and the first VGT UMD ring and primitive/index type registers.

## Control Flow

There is no runtime control flow. Preprocessor expansion is linear: each macro binds a symbolic register name to an offset or base-index selector. Include order matters because duplicate macro names would be compile-time conflicts, but this chunk only defines constants.

Driver control flow that uses this header is outside the chunk. Typical consumers pass these symbols to AMDGPU accessors such as register read/write macros, which combine the register offset with a selected MMIO base. The `_BASE_IDX` companion is therefore part of the addressing contract, not optional metadata.

## State And Data Effects

This chunk does not allocate storage or mutate state. Its data effect is compile-time name binding.

The hardware state represented by the constants is broad and stateful when accessed by driver code: queue descriptors and doorbells alter CP scheduling; DB/CB/PA/SPI/VGT registers define graphics pipeline context; GDS and scratch registers affect per-VMID and shader-visible resources; DMA, coherency, semaphore, and wait registers affect synchronization and memory operations. The risks belong to consumers writing these registers, but the register names and base indices here determine which hardware state those consumers touch.

## Dependencies

- Depends on generated-header conventions used across AMDGPU ASIC register files: `mm...` names for register offsets and `mm..._BASE_IDX` names for address-block selectors.
- Depends on the surrounding `gc_10_1_0_offset.h` content for adjacent macros, address-block continuity, include guards, and other GC register ranges.
- Depends on companion headers in the same ASIC register family, especially mask/shift headers, for bitfield meanings. This chunk only gives offsets, not field layout.
- Depends on AMDGPU register-access helpers elsewhere in the Linux DRM AMD driver to interpret offsets and base indices.
- Several address values are intentionally reused across different base-index/address-block contexts. Consumers must combine the offset with the correct base index and register accessor path.

## Risks And Invariants

- The chunk begins at line 4976 with `mmCPC_DDID_BASE_ADDR_LO_BASE_IDX`; the matching `mmCPC_DDID_BASE_ADDR_LO` value is line 4975 outside this chunk. Any parser that assumes chunks start on complete register/base pairs will misrepresent this first symbol.
- Base index changes from `0` to `1` at `gc_gfxdec0` line 5730. Mixing base-index-0 and base-index-1 registers with the wrong addressing helper can target the wrong MMIO block.
- Intentional aliases exist and should not be de-duplicated blindly. Examples include `mmCPC_DDID_BASE_ADDR_HI`/`mmCP_DDID_BASE_ADDR_HI`, `mmCPC_DDID_CNTL`/`mmCP_DDID_CNTL`, `mmCP_RB0_ACTIVE`/`mmCP_RB_ACTIVE`, `mmCPG_RCIU_CAM_DATA` and its phase aliases, `mmCP_HPD_MES_ROQ_OFFSETS`/`mmCP_HPD_ROQ_OFFSETS`, and multiple CP/ME atomic-preop aliases.
- Some numeric offsets repeat across different address blocks, for example DIDT/CAC/TCP/GDS offsets around `0x2020`-`0x20fb` later overlap CP offsets in `gc_gfxudec`. These are not necessarily hardware aliases because the base address block differs.
- Repeated register families such as viewport 0-15, GDS VMID0-15, SPI PS input 0-31, CB color target 0-7, and stream/counter low/high pairs rely on contiguous naming and offsets. Missing or reordered macros could break table-driven code that assumes the generated sequence.
- Low/high address and data pairs must be used together by consumers. This chunk includes many `_LO`/`_HI` pairs for fences, ring pointers, metadata bases, DMA addresses, coherency bases, and indirect draw/dispatch/index addresses.
- Register names with `RESERVED` are still exposed as offsets. Consumers should treat them as hardware-reserved unless another source documents safe use.
- This header provides no type safety. The compiler cannot distinguish read-only status registers, write-only doorbells, index/data windows, counters, or destructive control registers.

## Unresolved Cross-Chunk References

- The address block active before line 4976 is opened in an earlier chunk. The register value for `mmCPC_DDID_BASE_ADDR_LO` is line 4975, just outside this range.
- The chunk ends at `mmVGT_INDEX_TYPE_BASE_IDX`; the following `mmVGT_STRMOUT_BUFFER_FILLED_SIZE_0` and later VGT/GE/WD/IA registers continue in the next chunk.
- Include guards, generated-file provenance, and earlier/later address blocks in `gc_10_1_0_offset.h` are outside this range.
- Bitfield definitions for the registers are not present here and must be resolved through companion mask/shift headers.
- Runtime users that program these registers are outside this chunk, so read/write ordering requirements, locking, reset sequencing, and ASIC-specific workarounds cannot be inferred from this table alone.
