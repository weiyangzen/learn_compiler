# Chunk Research: chunk_4496ce54028e_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_offset.h`
Line range: 2454-4940

## Scope

This chunk is a generated AMD GC 12.1.0 register-offset header segment. It contains C preprocessor constants only: `reg...` register offset macros and paired `reg..._BASE_IDX` macros, grouped by generated `// addressBlock:` and `// base address:` comments. There are no functions, structs, enums, local variables, include directives, branches, loops, or executable statements in this range.

The range starts inside the tail of the `SDMA1_SDMA_QUEUE9` register family at `regSDMA1_SDMA_QUEUE9_MIDCMD_DATA4` and ends at the first macro of the next CP GFX RS64 family, `regCP_GFX_RS64_INTERRUPT0`. It contains 2,399 visible `#define` lines. The chunk crosses many complete address blocks but its first and last logical families are incomplete because the requested line range cuts through generated block boundaries.

## APIs And Data Defined

The exported API surface is the macro namespace:

- `reg<REGISTER_NAME>` gives a generated register offset used by SOC15/GC register access helpers.
- `reg<REGISTER_NAME>_BASE_IDX` gives the companion base-index selector, either `0` or `1` in this chunk.
- Address-block comments describe the generated hardware decode block and a hardware base address, but they are comments and do not compile into symbols.

Visible address blocks and register families:

- Carry-in from an earlier SDMA1 queue block: lines 2454-2485 finish `SDMA1_SDMA_QUEUE9` mid-command data, utilization, wait threshold, MQD base/control/status, and dummy registers. These use base index `0`.
- `CHIP_XCD_gfxip_xcc_gfx_cpwd_sdma_sdmahypdec:1`: SDMA1 hypervisor and virtualization registers, including VM context, virtual reset request, public/context register type windows, VM control, MCU control, and instruction-cache base/control/op registers. These use base index `1`.
- `sdmapspdec:1`: `regSDMA1_SDMA_MCU_DM_FROM_RST_ADDR_OFFSET`.
- `sdmaperfsdec:1` and `sdmaperfddec:1`: SDMA1 performance counter configuration/select registers and counter result low/high registers.
- `sdmapwrdec:1`: SDMA1 clock-gating control `regSDMA1_GFX_ICG_SDMA_CTRL`.
- `cpwd_grbmdec`: GRBM core control, status, interrupt, trap, read/write error, scratch, power, unit-disable, invalid-pipe, fence-range, and interface-control registers.
- `cpwd_cpdec`: CP/CPC/CPF debug/status, ring buffer, preemption, ROQ/STQ/MEQ thresholds and status, command index/data, interrupt, and privilege-violation registers.
- `cpwd_padec`: VGT/GE/WD/IA front-end FIFO depth, UTCL1 status/control, SA disable, status, and pipe-control registers.
- `cpwd_shdec`: compute dispatch setup and shader-state offsets, including dispatch dimensions/start/restart, program resource registers, VMID, user accumulators, user data 0-31, static thread management aliases, wave restore, relaunch aliases, dispatch tunnel/end, and reserved shader registers.
- `pfonly_gccacdec`: GC CAC, EDC, throttle, stall pattern, hysteresis, weighted data, indirect index/data, and per-domain CAC weight registers. This block uses base index `1`.
- `gc_ea_cpwd_gceadec`: EA/SDP arbitration, credit, reserve, backdoor credit/data/misc control, error status/log, invalid opcode, poison/parity injection/log, and enable registers.
- `cpwd_gcrdec`: GCR PIO and NHTOE control/data registers.
- `cpwd_cppdec`: a large CP graphics/front-end block covering interrupts, CU masks, UTCL1, ring-buffer aliases, VMID/priority, doorbell ranges, firmware F32 interrupts, program counter and interrupt routine bases, GFX HQD/MQD, CP DMA watchpoints, busy hysteresis, error-address logging, RCIU CAM aliases, timestamp offsets, SDMA command status, and soft reset controls.
- `cpwd_cpphqddec`: compute HQD/MQD queue state, including MQD base, HQD active/VMID/priority/quantum, PQ and IB base/read/write pointers, doorbell controls, dequeue/offload, atomics, HQ scheduler/status aliases, EOP, context save/suspend state, AQL, DDID, KD, and error/status registers.
- `cpwd_gfxdec0`: coherency destination bases, CP context/perf status, unmapped queue registers 0-63, unmapped doorbell, and queue bank registers.
- `cpwd_pfvf_grbmdec`: PF/VF GRBM graphics control and a `NOWHERE` sink register.
- `pfonly_cpdec`: CP fetcher and DFY command/data window registers.
- `pfonly_cpphqddec`: HPD/MES ROQ offset aliases and HPD status.
- `pfonly_gcrdec`: PF-only GCR general, target-disable, command/status, and spare registers.
- `cpwd_gfxudec`: user-visible CP, scratch, performance/stat counter, DMA, IB, DB, coherency, GRBM index, primitive/index/draw/dispatch, and geometry-engine offsets.
- `cpwd_cprs64dec`: CP MES and MEC RS64 register offsets, including program counter and trap vectors, interrupt enable/pending/data registers, scratch/status/cause/address registers, cycle/time counters, GP registers, local/instruction/scratch apertures, cache controls, perfcount, and exception/status registers. The chunk ends immediately after `regCP_GFX_RS64_INTERRUPT0`, so the following GFX RS64 registers are outside this range.

Several aliases intentionally share the same offset, for example `regCP_RB0_RPTR`/`regCP_RB_RPTR`, `regCOMPUTE_DESTINATION_EN_SE0`/`regCOMPUTE_STATIC_THREAD_MGMT_SE0`, `regCP_HQD_DMA_OFFLOAD`/`regCP_HQD_OFFLOAD`, `regCP_HQD_HQ_SCHEDULER0`/`regCP_HQD_HQ_STATUS0`, `regSCRATCH_REG_ATOMIC`/`regSCRATCH_REG_CMPSWAP_ATOMIC`, and `regCP_MES_INTR_ROUTINE_START`/`regCP_MES_MTVEC_LO`.

## Control Flow

There is no direct runtime control flow. The only ordering in this chunk is generated register-map ordering:

1. A GC 12.1.0 driver translation unit includes this offset header with `gc_12_1_0_sh_mask.h`.
2. Driver code references a `reg...` macro through helpers such as `SOC15_REG_OFFSET`, `RREG32_SOC15`, `WREG32_SOC15`, or register table macros.
3. The helper combines the register offset, base index, and SOC/IP instance information to form a hardware access.
4. Field masks/shifts from the companion shift/mask header are applied by the caller when a register is not written as a full raw value.

The generated sequence is still operationally important for code that iterates over contiguous register windows. For example, HQD/MQD save/restore code can depend on the apparent order from `regCP_MQD_BASE_ADDR` through later `regCP_HQD_*` offsets; alias and gap handling must remain deliberate.

## State And Data Effects

This header segment has no mutable C state and performs no reads or writes. Its constants describe persistent hardware address state for GC 12.1.0.

State affected by consumers includes:

- SDMA1 queue and virtualization state, including MQD locations, VM context, reset, and SDMA performance counters.
- GRBM global graphics status/control, scratch registers, trap/error reporting, unit-disable state, and instance-selection state.
- CP graphics and compute rings, queue descriptors, doorbells, ring read/write pointers, privilege violations, interrupt routing, and firmware program-counter state.
- Compute dispatch, shader program resources, user data, wave restore, relaunch, and static thread-management registers.
- Power, throttle, CAC, EDC, DIDT, stall-pattern, and clock-gating controls/counters.
- EA/GCR arbitration, credit, backdoor, and error-injection/logging state.
- User-visible CP statistics, scratch, DMA, indirect draw/dispatch, coherency, and geometry-engine state.
- MES/MEC RS64 microcontroller and firmware state, including trap vectors, local apertures, machine status/cause registers, timer/interrupt data, and cache operation controls.

The chunk itself does not indicate access permissions, reset values, bit layout, read/write side effects, or required programming order. Those semantics live in hardware documentation, generated companion headers, and AMDGPU consumer code.

## Dependencies

- Matching field definitions are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_sh_mask.h`.
- The rest of `gc_12_1_0_offset.h` supplies the include guard, earlier SDMA1 queue registers, later CP GFX RS64 registers, and remaining generated blocks.
- Direct include consumers visible in this tree include:
  - `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v12_1.c`
  - `sources/linux/drivers/gpu/drm/amd/amdgpu/mes_v12_1.c`
  - `sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v7_1.c`
  - `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v12_1.c`
  - `sources/linux/drivers/gpu/drm/amd/amdgpu/imu_v12_1.c`
  - `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gfx_v12_1.c`
  - `sources/linux/drivers/gpu/drm/amd/amdgpu/soc_v1_0.c`
- KFD queue-management files include the companion shift/mask header and rely on the same GC 12.1 register contract through generated names and MQD/HQD layout expectations.
- Register helper dependencies include the AMDGPU SOC15 GC base-address machinery, not visible in this chunk. `_BASE_IDX` values are part of that contract and must stay aligned with generated IP base tables.

## Risks And Invariants

- Numeric offsets are an ASIC ABI. A one-value edit can compile cleanly while making the driver access the wrong hardware register.
- Every `reg...` offset macro should be treated as paired with its adjacent `reg..._BASE_IDX`; using the offset without the intended base index can target the wrong aperture.
- Base index transitions are meaningful. This chunk mixes base index `0` core CP/GRBM/PA/SH/HQD windows with base index `1` PF-only, per-XCD, SDMA1, GFX user, and RS64 windows.
- Alias offsets are intentional and semantic. Duplicate-offset checks or mechanical renames must not assume all repeated numeric values are bugs.
- Repeated indexed families are vulnerable to off-by-one mistakes: `COMPUTE_USER_DATA_0..31`, `CP_UNMAPPED_QUEUE0..63`, `CP_MES_INTERRUPT_DATA_16..31`, `CP_MEC_RS64_INTERRUPT_DATA_16..31`, `CP_MES_GP0..9`, and `CP_MEC_GP0..9`.
- Registers ending in `_LO`/`_HI` must remain paired when consumers program 64-bit addresses, timestamps, counters, trap vectors, local apertures, and queue pointers.
- Queue, doorbell, MQD/HQD, VMID, privilege, and interrupt registers are high-risk because they affect scheduling, isolation, and GPU command execution.
- This is generated source. Manual formatting, reordering, or selective cleanup can obscure generator parity and make future vendor updates harder to audit.

## Unresolved Cross-Chunk References

- Lines before 2454 contain the beginning of `SDMA1_SDMA_QUEUE9`, including ring buffer, IB, doorbell, CSA, scheduling, preempt, and earlier mid-command data registers. This chunk only sees the tail of that queue's register map.
- Lines after 4940 continue the `cpwd_cprs64dec` block with the rest of the CP GFX RS64 register family. This chunk only includes `regCP_GFX_RS64_INTERRUPT0` and none of its companion `_BASE_IDX` or following interrupt/cache/local-aperture registers.
- Field interpretation for every register in this chunk requires `gc_12_1_0_sh_mask.h`; offsets alone cannot identify bit meanings.
- Reset/default values are not provided here. Any initialization analysis must consult the matching default-value source or the C code that writes literal defaults.
- Access permissions, polling requirements, indirect-index protocols, firmware ownership, and virtualization restrictions are not visible in this generated offset slice.
