# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_offset.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_offset.h`
Chunk count: 5

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_offset.h/chunk-30c412fd2c47-00001-of-00005_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_offset.h/chunk-30c412fd2c47-00002-of-00005_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_offset.h/chunk-30c412fd2c47-00003-of-00005_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_offset.h/chunk-30c412fd2c47-00004-of-00005_research.md` |
| 5 | 1048576-1275849 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_offset.h/chunk-30c412fd2c47-00005-of-00005_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-30c412fd2c47-00001-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_offset.h`

**Purpose:**  
This generated-style AMDGPU register offset header defines MMIO register offset macros for the GC 11.0.3 graphics IP block. The visible chunk is entirely preprocessor constants: no functions, structs, executable logic, or includes. It is guarded by `_gc_11_0_3_OFFSET_HEADER`.

**Important Symbols / Configuration:**  
The file maps hardware register names to numeric offsets plus matching `*_BASE_IDX` selectors. Visible register groups are organized by `addressBlock` comments and base addresses, including:

- `gc_sdma0_sdma0dec` and `gc_sdma0_sdma1dec`: SDMA engine register blocks with control, status, timestamp, queue, ring buffer, indirect buffer, doorbell, preemption, AQL, mid-command, UTCL1, atomic, error, and scratch registers.
- SDMA queue definitions are repeated for queues `0` through `7` per SDMA engine, with regular offset spacing.
- `gc_sdma0_sdma0hypdec` / `gc_sdma0_sdma1hypdec`: hypervisor/virtualization-related SDMA registers such as `UCODE_ADDR`, `UCODE_DATA`, `VM_CTX_*`, `ACTIVE_FCN_ID`, `VIRT_RESET_REQ`, and register type tables.
- SDMA performance blocks: `*_perfsdec` for performance counter configuration/select registers and `*_perfddec` for counter data/result registers.
- Graphics core blocks: `GRBM`, `CP`, `PA`, `SQ`, `SHS`, `TP`, `GDS`, and beginning of `RB` register definitions.

`*_BASE_IDX` values are visibly either `0` or `1`, likely selecting different register aperture/base tables in AMDGPU register access helpers.

**Dependencies:**  
This header has no direct C dependencies in the visible chunk. It is meant to be included by AMDGPU driver source or other generated headers that use `regFOO` constants with register read/write macros. Correct use depends on external code knowing how to combine offsets with `BASE_IDX`.

**Integration Role:**  
The file provides the authoritative symbolic names for GC 11.0.3 register access. Driver code can use macros such as `regSDMA0_CNTL`, `regGRBM_STATUS`, `regCP_STAT`, or `regSQ_CONFIG` instead of hard-coded offsets. It is ABI/binary-tooling relevant because these constants directly encode hardware register layout for this GPU IP version.

**Risks:**  
Incorrect offsets or `BASE_IDX` values would cause reads/writes to target the wrong hardware register, which can break GPU initialization, scheduling, reset, virtualization, performance counters, or debugging. The visible chunk is highly repetitive, so copy-generation errors are plausible if edited manually. The chunk ends mid-definition at `#define regDB_DEBUG5`, so this is only a partial view and cannot confirm file completeness or closing header guard.

**Study Notes:**  
Treat this as generated hardware metadata, not hand-authored logic. Useful patterns to recognize:

- SDMA0 register offsets start at `0x0000`; SDMA1 mirrors many names at `0x0600`.
- Per-queue SDMA register groups repeat with predictable fields: `RB_*`, `IB_*`, `DOORBELL*`, `CSA_ADDR_*`, `SCHEDULE_CNTL`, `PREEMPT`, `RB_AQL_CNTL`, and `MIDCMD_*`.
- Higher-level GC blocks begin after SDMA definitions, with `GRBM` around `0x0da0`, `CP` around `0x0e20`/`0x0f3c`, `PA` around `0x0fcd`, `SQ` around `0x10a0`, and shader/texture/GDS/RB blocks afterward.
- Register names encode subsystem purpose; bit meanings are not present here and would require corresponding mask/shift headers or hardware docs.

### Chunk 2: `chunk-30c412fd2c47-00002-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_offset.h`

Partial chunk of an AMD GPU Graphics Core 11.0.3 register-offset header. The visible code is almost entirely preprocessor `#define` constants mapping symbolic register names to hexadecimal offsets, with paired `*_BASE_IDX` macros selecting a register base index, usually `0` and sometimes `1`.

Purpose: provide stable symbolic names for MMIO/register programming in AMDGPU driver code. Consumers can refer to names like `regGCVM_L2_CNTL`, `regCOMPUTE_PGM_LO`, or `regCP_HQD_ACTIVE` rather than hard-coded offsets.

Important visible register groups:

- `gc_gceadec`, `gc_gceadec2`, `gc_gceadec3`: GCEA arbitration, DRAM/IO priority, CAM, SDP credits/reserves, error/status, DSM, MAM, and miscellaneous controls.
- `gc_rmi_rmidec`: RMI control/status, XBAR config, UTCL1 controls, scoreboard, XNACK debug, redundancy.
- `gc_gcvmsharedpfdec`, `gc_gcvml2pfdec`, `gc_gcvml2vcdec`: GPU VM aperture, framebuffer/system memory ranges, L2 controls, protection fault reporting, invalidation engines, context controls, page table base/start/end addresses, and PTE cache fragment sizing.
- `gc_gcatcl2dec`, `gc_gcl2tlbpfdec`: ATC L2 and L2 TLB controls/status, cache data, translation assist request/response registers.
- `gc_gcvml2*`, `gc_gcatcl2*`, `gc_gcl2tlb*` perf blocks: perf counter low/high result registers and config/select/mode registers.
- `gc_gcvml2pspdec`, `gc_gcl2tlbpspdec`: PSP-side VM/IOMMU/MARC and translation fault/assist control registers.
- `gc_shdec`: shader program registers for PS/GS/HS/ES/LS stages, shader user data arrays, accumulators, compute dispatch/program/resource/user-data registers.
- `gc_cppdec`, `gc_cpphqddec`: command processor, ring buffer, doorbell, interrupt, queue, HQD/MQD, suspend/resume, DDID, DMA watch, and debug/status registers.
- `gc_spipdec`, `gc_spipdec2`: SPI arbitration, throttling, wave/context-save, compute queue reset, per-pipe workload percentage controls.
- `gc_tcpdec`: TCP watchpoint address/control registers.
- `gc_gdspdec`: beginning of GDS VMID base/size register table; chunk ends mid-definition.

Dependencies are implicit C preprocessor inclusion only. There are no functions, structs, includes, or local logic in this chunk. The file likely integrates with AMDGPU register access macros elsewhere that combine `reg*` offsets with `*_BASE_IDX` to address the correct hardware register aperture.

Risks and maintenance notes:

- Duplicate aliases intentionally map multiple symbolic names to the same offset, e.g. `regCOMPUTE_DESTINATION_EN_SE0` and `regCOMPUTE_STATIC_THREAD_MGMT_SE0`, `regCP_RB0_BASE` and `regCP_RB_BASE`, several `CPG_RCIU_CAM_DATA_PHASE*` names. Consumers must choose the semantic alias matching the register use.
- Offsets are hardware ABI. A wrong value or base index can program the wrong register and cause GPU hangs, VM faults, queue corruption, or broken perf/debug tooling.
- Repetitive numbered ranges are easy to corrupt manually: VM contexts `0..15`, invalidation engines `0..17`, MARC windows `0..15`, shader user data `0..31`, and queue/pipe priority blocks.
- This chunk starts and ends mid-file, so include guards, generated-file comments, surrounding address blocks, and later definitions are not visible here.

Study notes: treat this as generated ASIC register metadata, not handwritten driver behavior. When tracing usage, search for exact `reg...` names in AMDGPU source and pair them with the corresponding bitfield/mask header, since this file only gives register offsets, not field layouts or allowed values.

### Chunk 3: `chunk-30c412fd2c47-00003-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_offset.h`

This chunk is a generated-style AMD GPU register offset header for the GC 11.0.3 graphics block. It contains only C preprocessor constants: `reg...` symbols map named hardware registers to numeric offsets, and matching `reg..._BASE_IDX` symbols select the register base index, mostly `0` for earlier GDS/RAS entries and `1` for the later GC/GFX/PF blocks.

Important visible register groups include GDS VMID/resource/context-switch registers, RAS signature registers, GUS arbitration/QoS/cache-credit registers, a large `gc_gfxdec0` context-state range for depth buffer, color buffer, viewport/scissor, SPI, VGT, PA/SC, blend, DCC, and draw-state registers, plus PF/VF and PF-only control/debug/power blocks. Later visible blocks cover command processor state, scratch registers, DMA/IB/ST/DB buffers, event/fence addresses, performance counters, primitive/index setup, and coherency controls.

Dependencies are implicit rather than syntactic: this header has no includes, functions, structs, or types in the visible chunk. Its consumers are expected to include it from AMD DRM/AMDGPU code and pass these constants into register read/write helpers or packet-building logic. The address-block comments, such as `gc_gusdec`, `gc_gfxdec0`, `gc_pfonly_cpdec`, and `gc_gfxudec`, document the hardware decode region and base address used to derive the compact offsets.

Integration role is hardware ABI/binary-tooling critical. These constants define the exact MMIO or register-index contract between driver code and GC 11.0.3 hardware. They are likely paired with separate mask/shift headers for bitfield interpretation; this file only names register locations, not field layouts.

Notable risks: any incorrect offset or `_BASE_IDX` can route reads/writes to the wrong hardware register. Some names intentionally alias the same offset, for example `regCP_PIPEID`/`regCP_RINGID`, `regCP_HPD_MES_ROQ_OFFSETS`/`regCP_HPD_ROQ_OFFSETS`, `regSCRATCH_REG_ATOMIC`/`regSCRATCH_REG_CMPSWAP_ATOMIC`, and several `CP_*_PREOP` aliases, so deduplication tools must preserve names. The chunk begins mid-file with a truncated line (`E_IDX 0`) and ends mid-definition at `regVGT_NUM_INSTANCES_BASE_IDX`, so surrounding guards, earlier GDS VMID entries, and later registers are not visible here.

Study notes: treat this as generated register-map data, not hand-authored logic. The repeated pattern is `#define regNAME offset` followed by `#define regNAME_BASE_IDX base`. For analysis, group by `// addressBlock` comments and watch offset discontinuities; gaps usually indicate reserved or unavailable hardware registers rather than missing code.

### Chunk 4: `chunk-30c412fd2c47-00004-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_offset.h`

This chunk is a generated-style AMD GPU register offset header for the `gc_11_0_3` graphics IP block. It defines C preprocessor macros mapping symbolic register names to numeric MMIO/register offsets, plus matching `_BASE_IDX` macros, almost all set to `1`.

Purpose: provide compile-time constants used by AMD DRM driver code to read, write, program, or decode GPU hardware registers without hard-coding raw offsets.

Important visible symbol groups:

- Geometry / graphics frontend registers: `regVGT_*`, `regGE_*`, `regPA_SC_*`, `regPA_SU_*`, `regSPI_*`.
- Shader/thread tracing: `regSQ_THREAD_TRACE_USERDATA_*`, `regSQ_THREAD_TRACE_*`, `regSQ_PERFCOUNTER_*`, `regSQG_PERFCOUNTER_*`.
- GDS/global data share registers: `regGDS_*`, including atomics, streamout counters, and perf counters.
- Command processor RS64/MES/MEC/GFX registers under `gc_cprs64dec`, including `regCP_MES_*`, `regCP_MEC_*`, and `regCP_GFX_RS64_*`.
- Cache/interconnect blocks: `regGL1*`, `regGL2*`, `regCH*`.
- Performance monitor data and select blocks: `gc_perfddec` and `gc_perfsdec`, with many `*_PERFCOUNTER*_LO/HI`, `*_SELECT`, `*_SELECT1`, control, filter, and sample registers.
- RLC streaming performance monitor: `regRLC_SPM_*`.
- GDFLL/AVFS-related registers: `regGDFLL_*`, `regGRTAVFS_*` at the visible end.

Dependencies are purely preprocessor-level. This chunk contains no functions, structs, includes, conditional compilation, or type definitions. Its consumers must know how these offsets combine with the AMDGPU register access helpers and address block base/indexing conventions elsewhere.

Integration role: this file is ABI/binary-tooling relevant because incorrect offsets can cause the driver or diagnostic tooling to touch the wrong hardware register. The comments divide offsets by hardware `addressBlock` and show base addresses such as `0x32000`, `0x33400`, `0x34000`, and `0x36000`, while the defined register values are smaller encoded offsets such as `0x2800`, `0x2d00`, `0x3000`, and `0x3800`.

Risks:

- The chunk begins and ends mid-file, so include guards, generator metadata, and trailing definitions are unavailable here.
- Many register families are dense and repetitive; copy/generation errors would be hard to spot manually.
- Some symbolic aliases share the same offset, for example `regCP_MES_INTR_ROUTINE_START` and `regCP_MES_MTVEC_LO` both use `0x2801`, and their `_HI` variants both use `0x2802`. This may be intentional aliasing, but consumers must treat names as hardware-specific aliases, not unique addresses.
- Low/high counter ordering is not uniform across all groups: some define `_LO` then `_HI`, while visible `SPI` and `PC` perf counters define `_HI` before `_LO`. Code should use names, not assume adjacent ordering semantics.

Study notes: read this as a hardware register map, not executable logic. The key task is understanding which block owns a symbol, whether a pair is low/high, whether a register is data versus selector/control, and whether aliases point to the same offset. For compiler or binary-tooling work, these macros are useful as stable symbolic labels for decoding register accesses or command streams targeting AMD `gc_11_0_3`.

### Chunk 5: `chunk-30c412fd2c47-00005-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_offset.h`

This chunk is a generated-style AMD GPU register offset header for GC 11.0.3. It defines numeric MMIO/register offsets and indirect-register indices as C preprocessor macros, grouped by hardware `addressBlock` comments. Each normal register has a paired `*_BASE_IDX` macro, almost always `1`, indicating the register aperture/base index used by AMDGPU register access helpers.

Important visible register groups:

- `gc_grtavfs_*` / `grtavfsind`: RTAVFS/GRTAVFS controls, target frequency/voltage, soft reset, clock control, and indirect `ixRTAVFS_REG0` through `ixRTAVFS_REG194` with a visible gap at `REG188`.
- `gc_hypdec`, `gc_cphypdec`, `gc_grbm_hypdec`, `gc_gcvmsharedhvdec`: virtualization/hypervisor-facing GC, RLC, CP, GRBM, VM framebuffer-size/offset, VF doorbell/status, scheduling, semaphore, ucode, checksum, and pipe-steering registers.
- `gc_rlcdec` and `gc_rlcsdec`: large RLC/RLCS register maps covering firmware control, timers, interrupts, power gating, clock counters, doorbells, SRM, SPM/SPP profiling, IMU bootload/messaging, residency counters, and exception/status registers.
- `gc_pfvfdec_rlc`: PF/VF-facing RLC safe mode, SPM, scheduler, EOF, spare interrupt, and pace/RLCV interrupt registers.
- `gc_pwrdec`: graphics clock/power gating controls for shader, cache, geometry, CP, RLC, GL1/GL2, PH, CHC/CHCG, and related blocks.
- `gc_pspdec`: PSP/security/debug-facing CP/GRBM/RLC firewall and CAM registers.
- `gc_gfx_imu_*`: GFX IMU message, telemetry, interrupt, timer, reset, RAM, bootloader, and RLC interaction registers.
- `gccacind`, `secacind`, `sqind`: indirect index constants for CAC accounting/LUT/perf counters, SE CAC, and SQ wave debug state.

Dependencies are entirely preprocessor-level: consumers include this header to pass symbolic offsets into AMDGPU register access macros/functions. This file does not define bit fields, masks, structs, functions, or behavior; semantic interpretation depends on companion headers and driver code not present in the chunk.

Integration role: this is ABI/binary-tooling-relevant hardware metadata. Driver initialization, firmware loading, virtualization, debug, profiling, clock/power management, and register dumping code can depend on these exact constants matching the GC 11.0.3 hardware spec.

Risks:

- Incorrect numeric offsets can cause reads/writes to the wrong hardware register, with failures ranging from bad telemetry to hangs or security/virtualization breakage.
- Aliased macros are intentional-looking in places, e.g. `regCP_HYP_PFP_UCODE_ADDR` and `regCP_PFP_UCODE_ADDR` both map to `0x5814`; tooling should not assume one name per offset.
- The chunk begins mid-definition (`_WR_DATA ... 0x4b01`), so this is not a complete-file view.
- Indirect `ix*` constants are not MMIO offsets in the same sense as `reg*` macros; mixing access paths would be a common study/implementation error.

Study notes: read this as a map, not executable logic. The useful structure is the `addressBlock` grouping plus name prefixes: `reg*` are direct register offsets with base indices, while `ix*` are indirect indices selected through address/data register pairs elsewhere in the driver.
