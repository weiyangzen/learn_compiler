# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_offset.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_offset.h`
Chunk count: 6

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_offset.h/chunk-bf420a57024a-00001-of-00006_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_offset.h/chunk-bf420a57024a-00002-of-00006_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_offset.h/chunk-bf420a57024a-00003-of-00006_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_offset.h/chunk-bf420a57024a-00004-of-00006_research.md` |
| 5 | 1048576-1310720 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_offset.h/chunk-bf420a57024a-00005-of-00006_research.md` |
| 6 | 1310720-1311769 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_offset.h/chunk-bf420a57024a-00006-of-00006_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-bf420a57024a-00001-of-00006`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_offset.h`

This chunk is a C preprocessor register-offset header for AMD GC 12.1.0 SDMA-related hardware blocks. It contains only license text, an include guard start, address-block comments, and `#define` constants mapping symbolic register names to numeric offsets plus paired `_BASE_IDX` values.

Important symbols are the `regSDMA0_*` and `regSDMA1_*` macro families. The visible SDMA0 block starts with core decoder/control/status registers such as `regSDMA0_SDMA_DEC_START`, `SDMA_UCODE_REV`, `SDMA_POWER_CNTL`, `SDMA_CNTL`, `SDMA_STATUS*_REG`, `SDMA_ATOMIC_*`, `SDMA_UTCL1_*`, interrupt/error/RAS/poison registers, and queue control ranges for queues 0 through 9. Each queue repeats a fixed-looking register layout: ring buffer control/base/read/write pointers, IB control/base/size, doorbell state, CSA address, scheduling/preemption, context switch/status, mid-command data, utilization counters, wait threshold, and MQD base/control/status.

The chunk also exposes non-primary SDMA0 address blocks: virtualization/context registers under `sdmahypdec` (`SDMA_VM_CTX_*`, `SDMA_ACTIVE_FCN_ID`, `SDMA_VIRT_RESET_REQ`, context/public register type maps), PSP/reset-related `SDMA_MCU_DM_FROM_RST_ADDR_OFFSET`, performance counter selector/config blocks, performance counter data registers, and a power/clock-gating register `regSDMA0_GFX_ICG_SDMA_CTRL`. SDMA1 begins later with the same visible core and queue macro pattern, offset by a separate address block comment and values starting around `0x0600`; the provided chunk cuts off during `regSDMA1_SDMA_QUEUE9_MID...`.

Dependencies are minimal in this visible portion: no includes, structs, functions, or type dependencies appear. Integration is via compile-time constants consumed by other AMD DRM source or headers that perform MMIO/register access. The `_BASE_IDX` companion macros are part of the addressing scheme: visible core SDMA decoder and queue registers use base index `0`, while several higher-address ancillary blocks use base index `1`.

Risks are mostly maintenance and correctness risks. These constants are hardware ABI-style data: a wrong offset or `_BASE_IDX` can silently target the wrong register. The repeated queue layout makes copy/paste or generator errors hard to spot by review. This chunk provides offsets only, not field masks/shifts or semantic constraints, so users must pair it with the correct bitfield definitions and hardware programming sequence elsewhere. Because this is only chunk 1 of 6 and ends mid-symbol, completeness of the include guard, SDMA1 queue 9, later blocks, and any closing definitions cannot be assessed here.

Study notes: treat the `addressBlock` comments as the best local map for grouping registers. Learn the repeated queue stride pattern before inspecting call sites; it will make SDMA queue setup code easier to read. Pay attention to the split between public/core queue control registers and virtualization/performance/power blocks, especially where `_BASE_IDX` changes from `0` to `1`.

### Chunk 2: `chunk-bf420a57024a-00002-of-00006`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_offset.h`

This chunk is a generated-style C preprocessor register-offset map for AMD GC 12.1.0 graphics hardware. It contains only `#define` constants: register symbolic names mapped to numeric offsets, plus paired `*_BASE_IDX` constants selecting a register base/index domain. No functions, structs, includes, or executable logic are visible.

Important symbol groups visible:

- `regSDMA1_*`: SDMA1 queue, VM context, MCU, instruction-cache, performance counter, and power/control registers.
- `regGRBM_*`: graphics register bus manager control/status, reset, interrupt, trap, scratch, error, and indexing registers.
- `regCP_*`, `regCPC_*`, `regCPF_*`, `regCPG_*`: command processor, ring buffer, queue, interrupt, doorbell, DMA watch, HQD/MQD, preemption, VMID, and debug/status registers.
- `regCOMPUTE_*`: compute dispatch setup, program address/resources, dimensions, thread counts, user data registers `0..31`, relaunch, wave restore, and static thread management.
- `regGC_CAC_*`, `regGC_EDC_*`, `regDIDT_*`, `regPCC_*`, `regPWRBRK_*`: power/thermal/current accounting, throttling, weighted activity, and stall-pattern controls.
- `regGC_EA_CPWD_*`, `regGCR_*`: fabric/cache/request path controls, error injection/logging, PIO/NHTOE, and target control.
- `regCP_MES_*`, `regCP_MEC_RS64_*`: MES/MEC RS64 firmware-visible registers, including program counters, trap vectors, RISC-style machine CSRs, timers, interrupt data, local apertures, and general-purpose registers.

Configuration pattern: comments divide the file by hardware `addressBlock` and show a hardware base address, while each register macro gives the per-block offset used by driver code. `*_BASE_IDX` is either `0` or `1` in this chunk and appears to distinguish which base table/domain consumers should use.

There are many intentional aliases where different symbolic names share the same offset, for example `regCP_RB0_RPTR`/`regCP_RB_RPTR`, `regCP_HQD_DMA_OFFLOAD`/`regCP_HQD_OFFLOAD`, `regCOMPUTE_DESTINATION_EN_SE*`/`regCOMPUTE_STATIC_THREAD_MGMT_SE*`, and several `_LO` aliases for legacy/non-suffixed names. Consumers must treat these as alternate names for the same hardware register, not independent storage.

Dependencies are entirely preprocessor-level. This header is meant to be included by AMD GPU driver code or generated register-access helpers that combine `reg...` offsets with the matching `BASE_IDX`. The visible chunk itself depends on no other declarations.

Integration role: this file is hardware ABI/binary-tooling relevant. These constants encode the driver’s contract with GC 12.1.0 MMIO/register programming. Ring setup, dispatch submission, queue scheduling, performance counters, firmware control, and error/debug tooling can all depend on these exact numeric values.

Risks:

- The provided view starts and ends mid-file, so surrounding guards, includes, and adjacent definitions are unavailable.
- A malformed-looking first line, `CMD_DATA3_BASE_IDX 0`, is likely a chunk boundary artifact because the leading `#define reg...` portion is missing.
- Manual edits are high risk: a wrong offset or `BASE_IDX` can redirect MMIO accesses to unrelated hardware state.
- Alias definitions can confuse audits or generated tooling if duplicate offsets are treated as conflicts.
- PF/VF and `pfonly` blocks imply privilege-sensitive registers; using the wrong register set in virtualization paths could be unsafe.

Study notes: read this as a register database, not handwritten logic. The key learning path is to track one subsystem prefix at a time, understand its address block, note aliases, then find consumers that pass these macros into register read/write helpers.

### Chunk 3: `chunk-bf420a57024a-00003-of-00006`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_offset.h`

This chunk is a generated-style AMDGPU register offset header for GC 12.1.0 hardware. It contains `#define` constants mapping symbolic register names to numeric register offsets, plus paired `*_BASE_IDX` macros indicating which register base table index consumers should use.

Important visible symbol groups:

- `regCP_GFX_RS64_*`: CP graphics RS64 control, interrupt, local/data-cache aperture, scratch, instruction base/mask, general-purpose registers, pending interrupt, perfcount, and exception status offsets.
- `regCH*` and `regGLARB*`: channel and global arbiter controls/status/credits, including clock-gating override and DRAM burst controls.
- `*_PERFCOUNTER*_LO/HI` and `*_PERFCOUNTER*_SELECT*`: performance counter data and selector registers for CPG, CPC, CPF, GRBM, GE, CHC, GLARB, RLC, GCR, CHA, and related blocks.
- `regRLC_SPM_*`: streaming performance monitor configuration, ring buffer pointers, mux selection, accumulator RAM/control, pause/status, trigger values, and user data registers.
- `regRLC_GPU_IOV_*`, `regRLC_HYP_*`, `regCP_HYP_*`: virtualization/hypervisor, VF enable/mask/status, SDMA status, semaphores, context ranges, firmware/microcode upload/checksum, and CP/RLC virtualized control paths.
- `regRLC_*`: large RLC control/status surface covering timers, interrupts, power/clock gating, doorbells, SRM, UTCL errors, shader profiling, residency counters, IH status, LX6/XT core state, SMU messaging, and IMU bootload registers.
- `regRLC_RLCS_*`: RLCS decoder/control/status, exception/fence/power state, IOV scheduling, interrupt info, IMU/RLC messaging, memory power control, FED status, and decoder range markers.
- `regGFX_IMU_*`: IMU message registers, RLC communication, scratch registers, timers, interrupt controller, clock/reset/power controls, RAM access, and bootloader/I-RAM access.
- Final visible block begins SE-side `regGRBMH_*` and `regGE_*`/`regCC_GC_SHADER_ARRAY_CONFIG`, with `BASE_IDX` changing to `0`.

Dependencies are purely preprocessor-level in this chunk: there are no functions, structs, includes, or runtime logic visible. Integration depends on other AMDGPU code including this header and using these symbolic offsets with MMIO/register accessor helpers. The `*_BASE_IDX` values are part of that integration contract; most visible CP/RLC/IMU/IOV blocks use base index `1`, while visible SE/GRBMH/PA registers use base index `0`.

Notable risks:

- This is hardware ABI data. Incorrect offsets or base indices can cause reads/writes to the wrong GPU register.
- Several names alias the same offset, such as `regCP_HYP_PFP_UCODE_ADDR` and `regCP_PFP_UCODE_ADDR`, or `regCP_MES_IC_BASE_LO` and `regCP_MES_MIBASE_LO`; consumers must treat aliases as intentional hardware naming, not duplicate definitions to consolidate casually.
- Address block comments include byte-like base addresses, while macros define smaller register offset values; consumers must not mix the comment base address arithmetic with existing accessor conventions without checking the surrounding driver model.
- The chunk starts mid-file and ends mid-symbol, so header guards, includes, earlier blocks, and later definitions are not visible here.

Study notes: read this file as a register map, not hand-authored control flow. The useful way to navigate it is by block comments and prefix families (`CP_GFX_RS64`, `RLC_SPM`, `RLC_RLCS`, `GFX_IMU`, etc.). For debugging register access, verify both the symbolic offset and the paired `BASE_IDX`, and watch for aliased names where different driver subsystems may refer to the same hardware address.

### Chunk 4: `chunk-bf420a57024a-00004-of-00006`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_offset.h`

This chunk is a generated-style AMD GPU register offset header for GC 12.1.0. It contains only C preprocessor constants: each hardware register gets a `reg...` macro with a numeric offset/index and a paired `reg..._BASE_IDX` macro selecting base index `0` or `1`.

Visible address blocks cover many graphics pipeline units: `SQ/SQC/SQG`, `SPI`, `SX`, `TD/TA`, `DB/CB`, `RMI`, `UTCL1`, `TCP`, PA/SC rasterization state, shader program/user-data registers, color/depth render target state, VRS/HiZ/HiS, trap-screen/debug controls, and compute WGS dispatch registers. The chunk starts mid-definition and ends mid-definition, so this is only a partial view of the file.

Important symbols are register families rather than functions or types. Examples include `regSQ_CONFIG`, `regSQ_IND_INDEX`, `regSQ_IND_DATA`, shader setup registers such as `regSPI_SHADER_PGM_LO_PS`, `regSPI_SHADER_PGM_RSRC1_PS`, and repeated user-data ranges like `regSPI_SHADER_USER_DATA_PS_0` through `_31`. Graphics state blocks include viewport/scissor registers, `regCB_COLOR0_*` through `regCB_COLOR7_*`, depth/stencil registers like `regDB_Z_INFO`, and blend/raster controls such as `regCB_BLEND0_CONTROL`, `regPA_SU_SC_MODE_CNTL`, and `regPA_SC_AA_CONFIG`.

There are no includes, functions, structs, or build rules visible in this chunk. Its dependency is implicit: downstream AMDGPU driver code must include this header and use these macro names when programming MMIO/register packets. The paired `_BASE_IDX` values are ABI/tooling-relevant because register access helpers may combine the offset macro with the base-index macro; confusing `BASE_IDX 0` and `BASE_IDX 1` would target the wrong register aperture/base.

Integration role: this file is a hardware contract table for GC 12.1.0 register programming. It lets driver source use symbolic register names instead of hard-coded constants when configuring shader stages, render state, caches, debug/watchpoint/trap features, memory translation/cache controls, and compute dispatch state.

Risks: the values are dense, repetitive, and likely generated from hardware register specs, so manual edits are high risk. Off-by-one mistakes in repeated ranges such as viewport/scissor arrays, shader user-data slots, color target blocks, or `TCP_SET_HASH_MASK_*` registers could silently corrupt GPU programming. Another risk is using a register from a `BASE_IDX 1` block as if it belonged to a `BASE_IDX 0` block.

Study notes: treat this header as data, not logic. Read it by address block comments first, then by register prefix. `SPI` and `SQ` relate heavily to shader dispatch/programming/debug; `PA_SC`/`PA_CL`/`PA_SU` cover primitive assembly, clipping, scissor, viewport, raster, and sample state; `CB`/`DB` cover color/depth render targets; `TCP`/`UTCL1`/`RMI` expose cache/translation/interconnect controls.

### Chunk 5: `chunk-bf420a57024a-00005-of-00006`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_offset.h`

This chunk is a generated register-offset map for AMD `gc_12_1_0` graphics IP. It does not implement logic; it defines symbolic MMIO/indirect-register addresses and `*_BASE_IDX` selectors that driver code uses to program hardware without hardcoding numeric offsets.

- Purpose: provide compile-time names for register addresses across multiple GC sub-blocks. The visible chunk covers `WGS` compute/workgroup scheduling, `GL1` cache/control, `SE_CAC`/`DIDT` power-activity control, per-block performance counters, clock/power gating, VM/L2/UTCL2 address-translation registers, and `SQ` wave debug indirect indices.
- Important symbols/configuration:
  - `regWGS_COMPUTE_*`: compute dispatch/program state such as shader program address (`PGM_LO/HI`), resources (`PGM_RSRC1/2/3`), VMID, per-SE thread management, relaunch, dispatch packet/scratch base, and `USER_DATA_0..15`.
  - `regWGS_*` block: WGS microcontroller / RS64 / suspend-resume / local aperture / interrupt / scratch / metadata registers. Several pairs are low/high 64-bit halves.
  - `regGL1*`, `regGL1C*`, `regGL1XC*`: GL1 arbitration, burst control, credits, compression, UTCL0, and status registers.
  - `regSE_CAC_*`, `regDIDT_*`: shader-engine current/power aggregation and throttling weights/status, likely used by power-management and thermal-control paths.
  - `reg*_PERFCOUNTER*_LO/HI`, `reg*_SELECT`, `reg*_CFG`: counter result registers and matching selector/configuration registers for many blocks (`GE2_SE`, `GRBMH`, `PA_SU`, `PA_SC`, `SPI`, `PC`, `SQ`, `SQG`, `SX`, `TA`, `TD`, `TCP`, `GL1C`, `CB`, `DB`, `RMI`, `UTCL1`, `WGS`, etc.).
  - `regSQ_THREAD_TRACE_*`: thread-trace buffer base/size/control/status registers for shader tracing.
  - `regGCVM_*`, `regGCMC_*`, `regGCUTCL2_*`, `regGC_ATC_*`, `regGC_L2TLB_*`: GPU virtual-memory, L2 TLB/cache, invalidate engines, context page-table bases/ranges, fault controls/status, ATS/IOMMU, and perf counters.
  - `ixSQ_*`: indirect SQ debug/wave-state indices for reading per-wave status, PC, TTMPs, scratch base, exceptions, and allocation state.
- Dependencies: this header is only useful with code that performs register reads/writes and with companion headers that define bitfields/masks for these registers. The `addressBlock` comments and `base address` annotations show the hardware block partitioning the rest of the driver must honor.
- Integration role: this file is part of the hardware ABI layer between `amdgpu` source and GC 12.1.0 silicon. Any scheduling, VM, profiling, tracing, debug, or power-management code for this ASIC generation will reference these names rather than raw constants.
- Risks:
  - Same numeric offset can have multiple aliases with different semantic names, e.g. `regWGS_COMPUTE_DESTINATION_EN_SE0` and `regWGS_COMPUTE_STATIC_THREAD_MGMT_SE0`, or `regWGS_DC_BASE_LO` and `regWGS_MDBASE_LO`; callers must choose the name matching context.
  - The file is ASIC-version-specific; reusing it against another GC revision would silently target wrong registers.
  - `BASE_IDX` differs (`0` vs `1`) across blocks, so mixing addressing domains is an easy source of bugs.
  - No bit layout is present here, so misuse is easy unless paired with the correct mask/shift definitions.
  - Large repetitive VM context/invalidation ranges (`CONTEXT0..15`, `ENG0..17`) invite off-by-one and copy/paste errors in consumers.
- Study notes:
  - Read this file by register family, not linearly.
  - Treat `*_LO`/`*_HI` pairs as 64-bit values.
  - Pair performance result registers with their matching `SELECT`/`CFG` blocks elsewhere in the same header.
  - The `GCVM` region is the densest part of this chunk: it models page-table roots, valid ranges, fault reporting, and invalidation handshakes for many contexts/engines.
  - The trailing `ixSQ_*` entries are not normal MMIO offsets; they are SQ indirect index values for wave inspection/debug flows.

### Chunk 6: `chunk-bf420a57024a-00006-of-00006`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_offset.h`

Partial view of a generated-style AMD GPU register offset header for GC 12.1.0. This chunk closes a run of `#define` constants and the header guard.

Important visible symbols are wavefront state/debug register indices:

- `ixSQ_WAVE_TTMP10` through `ixSQ_WAVE_TTMP15`: mapped to offsets `0x0276` through `0x027b`.
- `ixSQ_WAVE_M0`: mapped to `0x027d`.
- `ixSQ_WAVE_EXEC_LO`: mapped to `0x027e`.
- `ixSQ_WAVE_EXEC_HI`: mapped to `0x027f`.

These constants are likely consumed by AMDGPU driver code that needs symbolic names for hardware register/index accesses. The `SQ_WAVE_*` names indicate shader queue wave state fields, including temporary trap registers, `M0`, and low/high halves of the execution mask.

Dependencies visible here are minimal: this is a preprocessor-only header with no includes or types in the chunk. Integration is via C/C++ source including this offset header and using the constants in register access macros or tables elsewhere.

Risks are typical for hardware ABI/register headers: the numeric values must exactly match the target ASIC specification. Any typo or drift can cause incorrect register reads/writes, broken debugging, GPU hangs, or silent misdiagnosis. Since this is only the tail of the file, also verify that the omitted preceding line before `0x0275` has a complete `#define` name.

Study notes: treat this file as data, not logic. Review usage sites for `ixSQ_WAVE_EXEC_LO/HI` and `ixSQ_WAVE_TTMP*` to understand whether these offsets are read-only debug state, writable control state, or part of trap/wave inspection paths.
