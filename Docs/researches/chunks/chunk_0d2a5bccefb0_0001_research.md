# Chunk Research: chunk_0d2a5bccefb0_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_8_0_sh_mask.h`
Line range: 1-4699

## Scope Overview

This chunk is the opening 4,699 lines of a generated AMD GFX 8.0 register mask header. It contains the MIT-style AMD register-documentation license, the include guard `GFX_8_0_SH_MASK_H`, and a large sequence of preprocessor constants. There are no C functions, structs, enums, inline helpers, or executable statements in this range.

The exposed API is the macro namespace itself. Each field is represented by a pair of constants named like `<REGISTER>__<FIELD>_MASK` and `<REGISTER>__<FIELD>__SHIFT`. Consumers combine these with AMDGPU helper macros such as `REG_SET_FIELD`, `REG_GET_FIELD`, direct shifts, and bitwise masks to pack or unpack 32-bit MMIO register values for GFX 8.0 hardware. The matching register address definitions live outside this file, for example `gfx_8_0_d.h`; this header supplies bit layout only.

## API Surface

### Header Guard and License

- Lines 1-25 define the license block and `GFX_8_0_SH_MASK_H` include guard.
- The file-level contract is entirely preprocessor-based. Including this header makes all visible field masks and shifts available globally.
- The guard is not closed inside this chunk because the full file continues to line 20836.

### Color Buffer Register Fields

- Lines 27-34 define full-width blend constant registers: `CB_BLEND_RED`, `CB_BLEND_GREEN`, `CB_BLEND_BLUE`, and `CB_BLEND_ALPHA`.
- Lines 35-46 expose global color-buffer DCC and color-control fields:
  - `CB_DCC_CONTROL` overwrite-combiner disable/sharing/watermark bits.
  - `CB_COLOR_CONTROL` degamma, mode, and `ROP3` fields.
- Lines 47-174 define repeated `CB_BLEND0_CONTROL` through `CB_BLEND7_CONTROL` fields. Each render target gets the same blend layout: color source blend, color combine function, color destination blend, alpha source/combine/destination blend, separate-alpha enable, global enable, and ROP3 disable.
- Lines 175-318 define per-render-target color base, pitch, slice, and view fields:
  - `CB_COLOR[0-7]_BASE__BASE_256B` full-width base addresses.
  - `CB_COLOR[0-7]_PITCH` tile and FMASK tile maxima.
  - `CB_COLOR[0-7]_SLICE` tile maxima.
  - `CB_COLOR[0-7]_VIEW` slice start/max fields.
- Lines 319-574 define `CB_COLOR[0-7]_INFO`. These include surface endian/format/type/swap fields, fast clear, compression, blend behavior, CMASK/FMASK/DCC enablement, and `CMASK_ADDR_TYPE`.
- Lines 575-910 define `CB_COLOR[0-7]_ATTRIB`, per-target `CB_COLOR[0-7]_DCC_CONTROL`, CMASK/FMASK base and slice fields, clear words, and DCC base fields.
- Lines 927-958 define global target and shader write masks, with 4-bit lanes for targets/outputs 0-7.
- Lines 959-1046 define color-buffer hardware control/configuration fields such as cache eviction points, FIFO/tag counts, overwrite-combiner controls, and debug-oriented "chicken bits".
- Lines 1047-1136 define CB performance counter filters/selectors and 64-bit counter low/high halves.
- Lines 1117-1136 also define CB clock-gating control fields via `CB_CGTT_SCLK_CTRL`.
- Lines 1137-1284 define CB debug buses 17-22. These expose busy, pending, FIFO, state, credit, and outstanding transaction fields for color-buffer pipeline diagnosis.

### Command Processor and Ring State

- Lines 1285-1330 define `CP_DFY_*` fields for a DFY/data-fill style engine: policy, memory type, reset/mode/enable, status counters, address high/low, data words 0-15, and command offset/size.
- Lines 1331-1420 define CPC/CP ring-buffer base and control fields:
  - `CP_CPC_MGCG_SYNC_CNTL` warmup/cooldown.
  - `CP_RB0_BASE`, `CP_RB_BASE`, `CP_RB1_BASE`, `CP_RB2_BASE` and high-address variants.
  - `CP_RB*_CNTL` buffer size, block size, memory type, swap, minimum availability, cache policy, no-update, and read-pointer-write enable fields.
  - `CP_RB*_RPTR_ADDR`, `CP_RB*_RPTR_ADDR_HI`, and `CP_RB*_WPTR` fields.
- Lines 1421-1702 define CP interrupt enable/status fields for global and ring-specific variants:
  - `CP_INT_CNTL`, `CP_INT_CNTL_RING[0-2]`.
  - `CP_INT_STATUS`, `CP_INT_STATUS_RING[0-2]`.
  - Repeated bit positions cover VM doorbell writes, ECC, WRM timeout, busy/context events, idle, privilege violations, opcode errors, timestamp, reserved-bit errors, and generic interrupts.
  - `CP_INT_STATUS_RING0` uses `GCNTX_BUSY_INT_STAT` where the generic status uses `CNTX_BUSY_INT_STAT`; consumers must use the exact macro name for that register variant.
- Lines 1703-1758 define device ID, ring/pipe priority counters, endian swap, ring VMIDs, pipe VMIDs, and CP/MEC doorbell range controls.
- Lines 1759-1816 define PFP, ME, CE, and MEC microcode address/data RAM fields.
- Lines 1817-1846 define CP/CPC/CPF clock-gating controls.
- Lines 1847-1868 define F32 interrupt and interrupt-disable fields for PFP, MEC1, and MEC2.
- Lines 1869-1912 define virtualization, CP power, memory sleep, ECC first occurrence, PQ write-pointer polling, and queue mask fields.

### CPC, CPF, MEC, and Performance State

- Lines 1913-2354 define CPC and per-MEC-pipe interrupt controls and statuses. The fields repeat over `CP_ME1_PIPE[0-3]` and `CP_ME2_PIPE[0-3]` for query status, dequeue request, ECC, SUA violation, WRM timeout, privilege, opcode, timestamp, reserved-bit, and generic interrupt bits.
- Lines 2355-2386 define `CP_ME1_INT_STAT_DEBUG` and `CP_ME2_INT_STAT_DEBUG` asserted-state debug bits.
- Lines 2387-2450 define ME1/ME2 priority counters, per-pipe priority fields, program counter starts, and interrupt routine starts.
- Lines 2451-2496 define context count limits, IQ wait timers, VMID reset/preempt/status, CPC interrupt context IDs, and PQ doorbell status.
- Lines 2497-2514 define CPC instruction-cache base/control/operation fields.
- Lines 2515-2598 define CPC busy/status registers, including MEC1/MEC2 busy bits, RCIU/ROQ/TCIU/scratch/QU/ATCL2IU status, and split busy-stat fields for MEC1 and MEC2 queues/pipes.
- Lines 2599-2628 define CPC stalled-state bits for RCIU, TCIU, MEC1/MEC2 packet decode/wait states, and ATC waits.
- Lines 2629-2708 define CPF status and busy-state fields for ROQ, CSF, semaphore, interrupt, TCIU, HQD, PRT, ATCL2IU, and dispatch/fetch subunits.
- Lines 2709-2728 define CPF stalled-state fields.
- Lines 2729-2752 define CPC free-count, MEC control halt/step/reset bits, MEC header dumps, and CPC scratch index/data.
- Lines 2753-2818 define CPG, CPC, and CPF performance counter select and low/high fields.

### Draw, Stream-Out, Atomics, Coherency, and DMA

- Lines 2819-2890 define draw object/window controls, PRT LOD stats, primitive-written/needed counters, pipe stats address, and many graphics-pipeline invocation/counter registers.
- Lines 2891-2912 define pipe-stats and stream-out memory type/cache controls, stream-out completion, and scratch registers.
- Lines 2913-2962 define PFP/ME atomic pre-operation words, GDS atomic pre-operation words, append address/data/fence fields, and memory read/write address/data registers.
- Lines 2963-3156 define semaphore, wait-reg-mem timeout, and CP coherency controls. `CP_COHER_CNTL` is a broad synchronization register covering TC, CB, DB, shader K-cache/I-cache, destination bases, and writeback/volatile-style action bits.
- Lines 3157-3224 define coherency size/base/status and destination base low/high fields.
- Lines 3225-3338 define CP DMA ME/PFP source/destination addresses, control fields, command fields, DMA buffer status, and read tag validity. ME and PFP variants share the same field layout.
- Lines 3339-3422 define PFP load controls, scratch access, ring/IB offsets, CE ring/IB offsets, completion status, predicate visibility, metadata bases, indirect draw/dispatch/index/GDS backup addresses, and sample status bits.

### CP Pipeline Diagnostics and Queue State

- Lines 3423-3538 define `CP_STALLED_STAT1`, `CP_STALLED_STAT2`, and `CP_STALLED_STAT3`, covering ME/PFP/CE/RBIU/RCIU/TCIU/ATCL stall causes, buffer waits, partial flush waits, append waits, and surface-sync clean/idle waits.
- Lines 3539-3576 define `CP_BUSY_STAT` and `CP_STAT` fields for parsing, ring/ROQ, DC, ATCL2IU, PFP, MEQ, ME, query, semaphore, interrupt, surface sync, DMA, RCIU, scratch RAM, CPC/CPG, CE, TCIU, and global `CP_BUSY`.
- Lines 3577-3726 define header dumps, GRBM free counts, CSF state, ME control, context status, ring read pointer, write-pointer polling/delay, CE/IB/ST base and buffer sizes, queue thresholds, available counts, command data, ROQ/STQ/MEQ/CEQ pointer stats, interrupt debug state, perfmon control, ring/pipe/VMID selectors, and HPD/HQD setup.
- Lines 3887-4152 define many HQD/MQD queue-management fields:
  - HQD active/VMID/persistent state, priorities, quantum, PQ base/RPTR/WPTR/doorbell/control, IB base/RPTR/control, IQ timer/RPTR, dequeue request, offload, semaphore command, message type, atomic pre-ops, HQ scheduler/status/control, MQD control, EOP base/control/RPTR/WPTR/events, context-save base/control/size, GDS resource state, HQD error, EOP memory write pointer, and done counts.
  - These are directly used by VI-generation KFD queue/MQD setup code, e.g. `kfd_mqd_manager_vi.c` includes this header and sets fields such as `CP_HQD_PQ_CONTROL__RPTR_BLOCK_SIZE__SHIFT`, `CP_HQD_PQ_CONTROL__PQ_ATC__SHIFT`, `CP_HQD_PQ_CONTROL__MTYPE__SHIFT`, and HQD doorbell/control bits.

### Depth Buffer Register Fields

- Lines 4169-4212 begin the DB/depth-buffer family with Z/stencil read/write bases, `DB_DEPTH_INFO`, `DB_Z_INFO`, and `DB_STENCIL_INFO`.
- Lines 4213-4260 define depth size/slice/view and DB render/count controls.
- Lines 4261-4308 define `DB_RENDER_OVERRIDE` bits for forcing HiZ/HiS behavior, shader Z order, fast-Z/stencil disables, cull/read/color-kill behavior, viewport/range controls, compression preservation, and valid/dirty forcing.
- Lines 4309-4332 define `DB_RENDER_OVERRIDE2` fields for partial squad launch, expclear optimizations, reg snoop, depth bounds, separate HiZ/HiS functions, preserve controls, and fast-pass disabling.
- Lines 4333-4380 define EQAA, shader control, depth bounds, clear values, HTILE base/surface/preload, and stencil ref/mask fields.
- Lines 4381-4440 define stencil compare-state, depth control, stencil operations, alpha-to-mask, and DB performance counter selects.
- Lines 4441-4500 define DB performance counter select1, low, and high registers.
- Lines 4501-4668 define `DB_DEBUG` and `DB_DEBUG2` fields for compression-disable/debug read controls, forced HiZ/HiS, cache miss behavior, sync disables, TC Z/range cache behavior, PREZ/REZ stalls, tile grouping, HTILE pairing, forwarding/coherency controls, and write-stall behavior.
- Lines 4669-4699 begin `DB_DEBUG3`, ending mid-register field list at `DB_DEBUG3__SLOW_PREZ_TO_A2M_OMASK_RATE_MASK`.

## Control Flow

There is no runtime control flow in this chunk. The effective flow is compile-time textual inclusion:

1. A source file includes `gfx_8_0_sh_mask.h`.
2. The include guard prevents duplicate macro definitions in one translation unit.
3. Call sites build or decode register values using paired mask/shift macros.
4. The resulting constants flow into MMIO reads/writes, saved MQD images, firmware/queue initialization, diagnostics, and performance-counter setup in other AMDGPU/KFD code.

The chunk therefore acts as data consumed by other code. Any behavioral sequencing, locking, register ordering, or MMIO side effects are outside this header and must be studied in consumers such as `amdgpu/gfx_v8_0.c`, `amdkfd/kfd_mqd_manager_vi.c`, and register access helpers.

## State and Data Model

- All state represented here is hardware register state. The header does not allocate storage or hold runtime state.
- Masks are 32-bit field masks. Many full-register fields use `0xffffffff`.
- Shifts are hexadecimal integer bit offsets. For a field, the intended packed value is typically `(value << FIELD__SHIFT) & FIELD_MASK`, or the repository's `REG_SET_FIELD` equivalent.
- Repeated register families encode indexed hardware instances:
  - Color render targets 0-7.
  - CB blend controls 0-7.
  - CP rings 0-2.
  - ME1/ME2 pipes 0-3.
  - Performance counters 0-3.
  - HQD queue state fields used by compute queues.
- Address fields use several alignment conventions visible in field names and masks:
  - `BASE_256B` fields are 256-byte granular.
  - Some low address fields start at shift 2 or 3, indicating 4- or 8-byte alignment.
  - High-address fields are often 8-bit or 16-bit upper portions, depending on register family.

## Dependencies

- Register offsets are not in this chunk. Consumers need matching definitions such as `mmCP_HQD_PQ_CONTROL` from `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_8_0_d.h`.
- Consumer macros such as `REG_SET_FIELD` and `REG_GET_FIELD` are defined elsewhere in AMDGPU headers and assume this naming convention: `<REG>__<FIELD>_MASK` and `<REG>__<FIELD>__SHIFT`.
- The register semantics are hardware-defined for AMD GFX 8.0/VI ASICs; this header does not validate legal values.
- KFD VI MQD management includes this header directly and consumes HQD/MQD fields for queue setup.
- The broader `gfx_v8_0.c` driver includes this header and uses many generated masks/shifts for device initialization, queue setup, clock/power controls, and diagnostics.
- Neighboring generated headers for GFX 6/7/9+ show similar macro families but with bit-layout differences. Code must include the generation-specific header that matches the target ASIC.

## Risks and Edge Cases

- This file is generated-style register data. Manual edits can silently corrupt MMIO programming with no compiler error if the macro still exists and has an integer value.
- Mask/shift pairs are atomic from a consumer perspective. Splitting or losing one side breaks `REG_SET_FIELD`/`REG_GET_FIELD` expansion.
- Some macro names contain unusual or misspelled hardware nomenclature, such as `SEMAPOHRE`, `Z_PASS_ACITVE`, `ADDR5_SWIZZLE_MASK_MASK`, `DISABLE_RAM_READ_SUPPRESION_ON_FWD`, and `RSVR`/`RSV` fields. These should not be "corrected" without regenerating all related headers and consumers.
- Related ASIC generations reuse register names with different layouts. For example, `DB_DEBUG3__SLOW_PREZ_TO_A2M_OMASK_RATE` differs between older GFX 6 and this GFX 8 header. Cross-generation code must not assume one header's bit positions apply to another.
- The chunk includes many debug and reserved fields. Setting them outside documented initialization sequences can change hardware scheduling, cache, compression, or synchronization behavior.
- Full-width masks such as `0xffffffff` can produce signed/unsigned warning or formatting differences in some contexts, depending on helper macro types. Existing AMDGPU code usually treats these as unsigned register values.
- Some fields affect cache coherency and synchronization (`CP_COHER_CNTL`, DB/CB compression and sync controls). Incorrect combinations can cause rendering corruption, stale cache data, hangs, or unreliable performance counters.
- This chunk ends at line 4699 in the middle of the `DB_DEBUG3` register definition. Any report or automated consumer that treats chunk-local data as complete will miss the matching shift for the last visible mask.

## Unresolved Cross-Chunk References

- The include guard closes after line 4699; the end of the header is in a later chunk.
- `DB_DEBUG3__SLOW_PREZ_TO_A2M_OMASK_RATE_MASK` is visible at line 4699, but its paired `DB_DEBUG3__SLOW_PREZ_TO_A2M_OMASK_RATE__SHIFT` is on line 4700, outside this chunk.
- Additional `DB_DEBUG3` fields continue after line 4699, including more forwarding, write-combine, EQAA, and stall-control bits.
- The DB register family continues substantially after this chunk; later chunks are needed for the rest of DB debug/control/performance state and all later graphics blocks.
- The corresponding register offset header, helper macro definitions, and consumer code are outside this chunk and are required to map these bitfields to actual MMIO addresses and behavior.
