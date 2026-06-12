# Chunk Research: chunk_be9374a16d52_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_1_offset.h`
Line range: 2517-4993

## Scope

This chunk is a generated AMD GC 9.1 register-offset header slice. It contains only C preprocessor constants and address-block comments: 2,433 `#define` lines in the requested range, plus generated `// addressBlock` and `// base address` markers. There are no functions, types, executable statements, includes, or conditionals.

The range starts inside an already-open compute register group with `mmCOMPUTE_RESTART_X`. The address-block comment for this compute group is before the requested range. It then covers full generated address blocks from `gc_cppdec` through `gc_gfxdec0`, starts `gc_gfxudec`, and ends at `mmCP_DMA_PFP_SRC_ADDR` without the paired `mmCP_DMA_PFP_SRC_ADDR_BASE_IDX`, which appears immediately after the range.

## APIs And Data Contract

The API surface is the set of `mm*` register-offset macros and their `*_BASE_IDX` companions. Consumers pass these names to SOC15 register helpers such as `SOC15_REG_OFFSET`, `RREG32_SOC15`, `WREG32_SOC15`, and offset variants. The helper contract is textual and numeric:

- `mmREGISTER` gives the register's dword offset inside a generated hardware address block.
- `mmREGISTER_BASE_IDX` selects the base index into `adev->reg_offset[ip##_HWIP][inst][base_idx]`.
- The effective MMIO address used by SOC15 helpers is `adev->reg_offset[GC_HWIP][inst][mmREGISTER_BASE_IDX] + mmREGISTER`.

Most macros in the first half of this chunk have `_BASE_IDX 0`. The `gc_gfxdec0` and visible `gc_gfxudec` definitions use `_BASE_IDX 1`, so preserving the register/base-index pairing is part of the ABI.

The chunk includes intentional alias definitions where different software names map to the same offset. Visible examples include `mmCP_RB0_BASE`/`mmCP_RB_BASE`, `mmCP_RB0_CNTL`/`mmCP_RB_CNTL`, `mmCP_RINGID`/`mmCP_PIPEID`, `mmCP_HQD_DMA_OFFLOAD`/`mmCP_HQD_OFFLOAD`, and several `mmCP_ME_*` aliases for atomic pre-op registers. These aliases likely preserve compatibility across command-processor naming schemes and should not be deduplicated mechanically.

## Register Blocks Covered

- Compute tail, lines 2517-2570: restart X/Y/Z, thread trace enable, dispatch and threadgroup IDs, relaunch, wave restore address, `COMPUTE_USER_DATA_0` through `COMPUTE_USER_DATA_15`, and `COMPUTE_NOWHERE`.
- `gc_cppdec`, base `0xc080`, lines 2575-2886: command processor debug/DFY registers; CPG/CPC/CPF UTCL1 controls; ring-buffer base, control, read/write pointers, priorities, VMID, interrupts, fatal/error status; ME/MEC microcode and queue state; MQD/HQD controls; ATC/VMID status; performance, queue, and CP status registers.
- `gc_cppdec2`, base `0xc600`, lines 2891-2928: scheduler doorbell controls, doorbell clear, graphics MQD base/control, ring-buffer status, UTCL1 status, soft reset, and CPC graphics control.
- `gc_spipdec`, base `0xc700`, lines 2933-3028: SPI arbitration, work-cycle-limit percentages, launch controls, LDS counters, debug/status fields, temporary-ring sizing, wave/PS input control, and SPI performance counters.
- `gc_cpphqddec`, base `0xc800`, lines 3033-3162: HQD graphics and pipe-queue state, queue base/addressing, RPTR/WPTR, doorbell, EOP, dequeue, semaphores, message controls, and HQD performance/debug registers.
- `gc_didtdec`, base `0xca00`, lines 3167-3170: DIDT indirect index/data registers.
- `gc_gccacdec`, base `0xca10`, lines 3175-3222: GC clock/activity controls, CAC controls, EDC configuration, and SE/GC CAC indirect index/data registers.
- `gc_tcpdec`, base `0xca80`, lines 3227-3268: TCP watchpoint address/count/control registers, EDC counters, ATC error status, and TCP performance counters.
- `gc_gdspdec`, base `0xcc00`, lines 3273-3508: GDS VMID base/size and GWS/OA allocation registers for VMIDs, ordered-wave controls, GDS debug/performance registers, and GDS context-switch counters.
- `gc_rasdec`, base `0xce00`, lines 3513-3568: RAS signature control, seeds, masks, U/V line controls, and per-block signatures for TA, TD, TCP, SPI, SQ, SX, DB, PA, SC, CB, BCI, and related graphics blocks.
- `gc_gfxdec0`, base `0x28000`, lines 3573-4760: graphics context/state registers for DB, PA, VGT, SPI, SX, CB, IA, WD, TA, coherency destinations, context controls, shader formats, scissor/viewport/window state, blend/color/depth state, streamout, NGG mode, and per-render-target color/DCC/base registers.
- `gc_gfxudec`, base `0x30000`, lines 4765-4993: beginning of user/context CP registers, including EOP done/fence data, pipe statistics counters, scratch registers, append/atomic/GDS atomic pre-op registers, semaphore/coherency registers, CP DMA ME registers, and the first PFP DMA source-address macro.

## Control Flow

There is no local control flow. Runtime behavior is created outside this header when AMDGPU code includes the file and uses one of these constants in a register access macro or packet-building path.

The typical external flow is:

1. Driver code selects the GC hardware IP and instance.
2. A SOC15 helper token-pastes or receives an `mm*` register macro.
3. The helper adds the macro's offset to the base selected by its `*_BASE_IDX`.
4. The driver reads, writes, polls, or emits a packet that targets the resulting hardware register.
5. Hardware state changes in the command processor, compute queue, shader, GDS, RAS, DB/CB/PA/VGT/SPI/SX, or CP DMA block.

This header does not encode ordering, polling, reset, clocking, power, context-save, interrupt, or error-recovery sequences. Those policies must come from consumers and hardware programming guides.

## State And Semantics

The state represented here is hardware register layout, not software storage. Each macro is a compile-time name for a GC 9.1 register offset, and each `_BASE_IDX` selects which GC base aperture should be used for that register.

Visible semantic groups include:

- Compute dispatch state: restart coordinates, dispatch IDs, threadgroup IDs, relaunch, wave restore addresses, and shader user-data registers.
- Command processor state: ring buffers, queues, HQDs, MQDs, doorbells, VMIDs, interrupts, ME/MEC/PFP status, EOP/fence signaling, DMA, atomics, semaphore waits/signals, coherency controls, and scratch registers.
- Shader and frontend state: SPI wave/input controls, VGT primitive/tessellation/NGG state, IA/WD enhancements, and PA viewport/scissor/rasterization state.
- Memory and shared-data state: GDS VMID allocation, GWS/OA state, TCP watchpoints, cache/coherency destination bases, and color/depth buffer base registers.
- Render backend state: DB depth/stencil/HTILE controls and CB render-target, DCC, FMASK/CMASK, blend, clear, and color-info registers.
- Reliability and debug state: RAS signatures, EDC/CAC controls, debug status, performance counters, and block-specific counter controls.

Many names imply side effects if written by consumers, especially reset, queue active, dequeue, doorbell, semaphore, atomic, CP DMA command, coherency, interrupt, and render-target base/control registers. This chunk provides only the address constants; access permissions, sticky status behavior, write-one-to-clear behavior, and required synchronization are not represented.

## Dependencies

This chunk depends on the surrounding header for the include guard, license header, and earlier/later generated register groups. The first visible compute registers rely on the previous chunk for their address-block context. The final visible `mmCP_DMA_PFP_SRC_ADDR` relies on the next chunk for its `_BASE_IDX` companion.

Consumers depend on AMDGPU SOC15 infrastructure, especially the register access macros in `soc15_common.h` that combine `reg##_BASE_IDX` and `reg`. The only direct include of this GC 9.1 offset header visible in this repository slice is `sources/linux/drivers/gpu/drm/amd/amdgpu/psp_v10_0.c`, while closely related GC 9.x offset headers are used by graphics and KFD code through the same SOC15 register-access pattern.

Correct use also depends on matching generated headers for this ASIC family:

- shift/mask headers define bit fields for many of these registers;
- default headers define reset/default values;
- `adev->reg_offset` initialization provides runtime base addresses for `GC_HWIP` and each base index;
- command submission and packet-building code must use register offsets in the expected units.

## Risks And Invariants

- The chunk is not semantically standalone. It begins after the compute block has already started and ends before `mmCP_DMA_PFP_SRC_ADDR_BASE_IDX`.
- Every usable SOC15 register macro needs a matching and correct `_BASE_IDX`. A missing or wrong base index can target the wrong MMIO aperture even if the offset value is correct.
- `BASE_IDX` changes from `0` to `1` at `gc_gfxdec0`/`gc_gfxudec`. Bulk transforms that assume one base index for the whole range would corrupt address calculation.
- Alias macros with identical offsets are intentional API compatibility points. Removing or renaming them can break consumers that use the alternate semantic name.
- The file is generated hardware metadata. Manual edits can silently redirect register reads/writes and are hard to catch unless affected consumer code compiles and runs on matching GC 9.1 hardware.
- Register names expose hazardous side effects, including ring pointer updates, queue activation/dequeue, doorbells, atomics, CP DMA commands, coherency operations, resets, and interrupt controls. This header does not protect consumers from writing those registers at the wrong time.
- Some registers are naturally paired or indexed, such as low/high address pairs, VMID arrays, per-color-target CB registers, per-counter lo/hi pairs, and GDS VMID entries. This chunk does not enforce paired writes, atomicity, alignment, or loop bounds.
- The `gc_gfxdec0` block contains dense graphics context state. Context save/restore, shadowing, SR-IOV/RLC-mediated access, and packet ordering constraints are all external to this chunk.

## Unresolved Cross-Chunk References

- The previous chunk is needed for the address-block comment and earlier compute register definitions that precede `mmCOMPUTE_RESTART_X`.
- The next chunk is needed for `mmCP_DMA_PFP_SRC_ADDR_BASE_IDX` and the rest of the PFP DMA, command-buffer, and later `gc_gfxudec` definitions.
- Bitfield meanings for the registers in this chunk require the matching GC 9.1 shift/mask header; this offset header only names register addresses.
- Default/reset values require the matching GC 9.1 default header.
- Runtime base-address population for `GC_HWIP` and base indices `0` and `1` is outside this file.
- Consumer sequencing for CP queues, HQD/MQD setup, doorbells, GDS allocation, render backend state, RAS signatures, CP DMA, atomics, and coherency operations is outside the requested range.
