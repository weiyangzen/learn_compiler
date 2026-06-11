# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_offset.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_offset.h`
Chunk count: 5

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_offset.h/chunk-f7ebb46a77ff-00001-of-00005_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_offset.h/chunk-f7ebb46a77ff-00002-of-00005_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_offset.h/chunk-f7ebb46a77ff-00003-of-00005_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_offset.h/chunk-f7ebb46a77ff-00004-of-00005_research.md` |
| 5 | 1048576-1236425 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_offset.h/chunk-f7ebb46a77ff-00005-of-00005_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-f7ebb46a77ff-00001-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_offset.h`

This chunk is a generated-style AMD GPU register offset header for the GC 11.0.0 graphics IP block. It contains preprocessor `#define`s mapping symbolic register names to MMIO register offsets, plus companion `*_BASE_IDX` values that identify the register base aperture/index used by AMDGPU register access helpers.

Important visible structure:

- Header guard: `_gc_11_0_0_OFFSET_HEADER`.
- License: MIT-style AMD copyright header.
- Main content is organized by `// addressBlock` comments with hardware base addresses.
- Defines are pure constants; there are no functions, structs, enums, or includes in this chunk.

Major address blocks visible:

- `gc_sdma0_sdma0dec`, base `0x4980`: SDMA0 core decode registers.
- `gc_sdma0_sdma1dec`, base `0x6180`: SDMA1 core decode registers.
- `gc_sdma0_sdma0hypdec` / `sdma1hypdec`: SDMA microcode/self-load/F32 control registers using `BASE_IDX 1`.
- SDMA perf blocks: `sdma0perfsdec`, `sdma1perfsdec`, `sdma0perfddec`, `sdma1perfddec`.
- Graphics core blocks: `gc_grbmdec`, `gc_cpdec`, `gc_padec`, `gc_sqdec`, `gc_shsdec`, `gc_tpdec`, `gc_gdsdec`, `gc_rbdec`, `gc_gceadec`.

Important symbols and patterns:

- SDMA queue register families repeat for queues `0..7` on both SDMA0 and SDMA1:
  - Ring buffer control/base/read/write pointers: `QUEUE*_RB_CNTL`, `RB_BASE`, `RB_RPTR`, `RB_WPTR`, high halves.
  - IB state: `IB_CNTL`, `IB_RPTR`, `IB_OFFSET`, `IB_BASE_LO/HI`, `IB_SIZE`.
  - Doorbells and scheduling: `DOORBELL`, `DOORBELL_LOG`, `DOORBELL_OFFSET`, `SCHEDULE_CNTL`.
  - Preemption/mid-command state: `PREEMPT`, `RB_PREEMPT`, `MIDCMD_DATA0..10`, `MIDCMD_CNTL`.
- SDMA1 offsets mirror SDMA0 offsets with a visible `0x0600` offset delta for the main decode block.
- `regCP_RB0_RPTR` and `regCP_RB_RPTR` are aliases to the same offset `0x0f60`.
- `BASE_IDX` is `0` for most ordinary GC/SDMA decode registers and `1` for higher-address hypervisor/perf counter decode windows in this chunk.

Dependencies and integration role:

- This file is consumed by AMDGPU driver code that needs stable symbolic names for hardware register access.
- It likely pairs with matching mask/shift headers for bitfield interpretation, but this chunk only provides offsets.
- Register access code can combine `regFOO` and `regFOO_BASE_IDX` with AMDGPU macros/functions to read/write the correct MMIO aperture.
- The constants are ABI/binary-tooling relevant because incorrect offsets can cause MMIO writes to the wrong hardware registers.

Risks:

- Manual edits are high risk; these values should stay synchronized with AMD hardware register database generation.
- The repeated SDMA queue patterns make copy/paste errors easy to miss.
- Alias symbols such as `regCP_RB_RPTR` may be intentional compatibility names; removing or changing them could break existing call sites.
- The chunk ends mid-define at `regGCEA_IO_WR_COMBINE_FLUSH_BASE_IDX`, so the visible file is incomplete and no conclusion should be drawn about final header closure or later address blocks.

Study notes:

- Treat this as a register map, not behavioral code.
- Learn the naming convention first: `reg<block>_<register>` plus `reg<block>_<register>_BASE_IDX`.
- For SDMA, compare queue blocks by offset stride to understand how driver code may index queues.
- For debugging register reads/writes, verify both the symbolic offset and its `BASE_IDX`; the numeric offset alone is not always enough.

### Chunk 2: `chunk-f7ebb46a77ff-00002-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_offset.h`

Partial view of an AMDGPU GC 11.0.0 register-offset header. This chunk is almost entirely preprocessor definitions mapping hardware register symbolic names to MMIO register offsets, plus companion `*_BASE_IDX` values. It is ABI/binary-tooling relevant because these constants are consumed by driver code and register-table tooling to address specific GPU blocks.

Important visible register groups are organized by `// addressBlock` comments and base addresses, including `gc_gceadec2/3`, `gc_rmi_rmidec`, `gc_pmmdec`, `gc_utcl1dec`, `gc_gcvmsharedpfdec`, `gc_gcvml2pfdec`, `gc_gcvmsharedvcdec`, `gc_gcvml2vcdec`, performance-counter blocks, virtualization/hypervisor blocks, shader block `gc_shdec`, command processor blocks `gc_cppdec` and `gc_cpphqddec`, SPI, TCP, GDS, and GUS. The symbols expose broad hardware surfaces: GCVM/GCMC VM apertures, page-table base/start/end registers for contexts 0-15, invalidation sem/req/ack/range registers for engines 0-17, shader program/user-data registers for PS/GS/HS/LS/compute, compute dispatch registers, CP ring/HQD/MQD/doorbell/context-save registers, watchpoint registers, GDS VMID allocation registers, and IO priority controls.

Dependencies are implicit C preprocessor consumers: other AMDGPU source files can include this generated-looking header and use `regFOO` names with low-level register read/write macros. `*_BASE_IDX` appears to select a register base aperture/index; visible values are mostly `0`, with some blocks using `1` for higher MMIO/address spaces such as `gc_rmi_rmidec`, VM perf blocks, hypervisor/PSP VM registers, and `gc_gusdec`.

Integration role is declarative, not executable. It gives stable symbolic names to raw offsets so driver implementation can configure GPU VM, shader stages, compute dispatch, queues, interrupts, perf counters, virtualization windows, and synchronization registers without embedding magic numbers. Aliased names intentionally share offsets in several places, for example `regCOMPUTE_DESTINATION_EN_SE*` with `regCOMPUTE_STATIC_THREAD_MGMT_SE*`, `regCP_RB0_*` with `regCP_RB_*`, `regCP_ME0_PIPE*` with `regCP_RING*`, and some HQD scheduler/status aliases.

Risks are mostly correctness and synchronization risks. A wrong offset or `BASE_IDX` can make the driver program the wrong hardware register. Alias definitions sharing offsets need to be intentional; automated deduplication or renaming could break semantic uses. Because this is a partial chunk, include guards, file provenance, generator comments, and surrounding register ranges are not visible. The chunk starts mid-stream with a stray `0`, so analysis should not assume it is syntactically complete by itself.

Study notes: read this as a hardware map. The `addressBlock` comments are the best landmarks, while register prefixes identify functional areas: `GCVM/GCMC/GCUTCL2` for graphics VM and translation, `SPI_SHADER_*` and `COMPUTE_*` for shader/dispatch state, `CP_*` and `CPC/CPF/CPG` for command processor queues and interrupts, `GDS_*` for global data share allocation, and `PERFCOUNTER` registers for instrumentation.

### Chunk 3: `chunk-f7ebb46a77ff-00003-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_offset.h`

This chunk is a generated-style AMD GPU register offset header for GC 11.0.0. It contains C preprocessor macros mapping hardware register symbolic names to numeric MMIO/register offsets, plus companion `*_BASE_IDX` macros. The visible portion is data-only: no functions, types, includes, conditionals, or executable logic.

Purpose: provide stable symbolic register names for AMDGPU driver code and related register programming paths. Consumers can use names like `regDB_RENDER_CONTROL`, `regPA_SC_RASTER_CONFIG`, `regCP_DMA_ME_COMMAND`, or `regSPI_CONFIG_CNTL` instead of hard-coded offsets.

Important visible structure:
- Each register generally appears as:
  - `#define regNAME 0x....`
  - `#define regNAME_BASE_IDX 1`
- Address block comments group offsets by hardware decoder/block and list a base address, for example:
  - `gc_gfxdec0`, base `0x28000`
  - `gc_pfvf_cpdec`, base `0x2a000`
  - `gc_pfonly_cpdec`, base `0x2e000`
  - `gc_gfxudec`, base `0x30000`
  - `gc_cprs64dec`, base `0x32000`
- The macro values are relative-looking register indices within the ASIC register namespace, not full byte addresses in this file.

Major register families visible:
- `GUS_*`: scheduling/priority, DRAM/IO arbitration, SDP credits/reserves, L1 channel/subarray counters, misc/error/status controls.
- `DB_*`: depth buffer render control, depth/stencil clear/base/info/control, occlusion counts.
- `PA_*`: primitive/rasterization/scissor/viewport/clip/VRS/conservative rasterization state.
- `CB_*`: color buffer target masks, blend controls, color target base/view/info/attrib/DCC registers for MRT slots 0-7.
- `SPI_*`, `SQ_*`, `SQC_*`: shader processor/input interpolation, scratch, debug, runtime/shader memory configuration, resource reservation.
- `CP_*`: command processor DMA, indirect buffers, fences, append/atomic/preop registers, counters, MES control.
- `VGT_*`, `GE_*`: vertex/geometry/tessellation/draw setup and counters.
- `GDS_*`: global data share reads/writes/atomics, ordered append, streamout counters.
- `DIDT_*`, `GC_CAC_*`, `SE_CAC_*`, `EDC_*`, `PCC_*`, `PWRBRK_*`: power, activity, throttling, energy/current or clock-related control/status/weight registers.

Notable aliasing:
- Some distinct macro names intentionally share the same offset, likely for semantic aliases or generation compatibility:
  - `regCP_PIPEID` and `regCP_RINGID` both `0x00d9`
  - `regCP_HPD_MES_ROQ_OFFSETS` and `regCP_HPD_ROQ_OFFSETS` both `0x1821`
  - `regSCRATCH_REG_ATOMIC` and `regSCRATCH_REG_CMPSWAP_ATOMIC` both `0x2048`
  - Several `CP_APPEND_*`, `CP_ATOMIC_*`, and `CP_ME_*` names share offsets.
  - `regCP_MES_INTR_ROUTINE_START` / `regCP_MES_MTVEC_LO` and corresponding `_HI` aliases share offsets.

Dependencies and integration role:
- This header depends only on the C preprocessor.
- It is likely included by AMDGPU GC 11.0.0 driver implementation and paired with related shift/mask headers for bitfield definitions, though those files are not visible here.
- The `_BASE_IDX` values are part of the AMD register access convention; visible entries all use base index `1`.
- The address block comments are important for tooling or humans correlating macro offsets with hardware blocks.

Risks:
- Register offsets are ABI/hardware-contract data. Any incorrect value can cause writes to the wrong hardware register.
- Aliased offsets are easy to misread as duplicates or copy-paste mistakes; automated cleanup could break meaningful names.
- This chunk starts mid-file and ends mid-definition (`regCP_MES_INTERRUPT_BASE_IDX` is cut off), so completeness cannot be verified from the provided text.
- The file contains only offsets, not field masks or access rules; using these names safely requires separate knowledge of register semantics and allowed access paths.
- PF/VF/PF-only block names imply virtualization-sensitive register regions. Code using these macros must respect access restrictions elsewhere.

Study notes:
- Read this as a register map, not normal handwritten logic.
- Preserve exact macro names, hex values, and aliases when modifying or regenerating.
- When tracing driver behavior, search for individual `reg...` names in call sites and pair them with bitfield headers before interpreting values.
- The base-address comments help segment the huge namespace into GPU functional blocks: render/depth/color, shader, command processor, GDS, power/throttle, and MES.

### Chunk 4: `chunk-f7ebb46a77ff-00004-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_offset.h`

This chunk is a register-offset definition header for AMD GPU GC 11.0.0 blocks. It contains only C preprocessor constants: `reg...` names mapped to hexadecimal register offsets, plus matching `..._BASE_IDX` constants, almost all set to `1`. The file is a hardware-facing ABI surface: driver code can use these symbols to program, inspect, or dump specific GPU registers without embedding raw offsets.

Important visible register groups include:

- CP MES/MEC/RS64 control and state registers around `0x2811`-`0x2aac`, including scratch, instruction pointer, machine-status-like registers, interrupt data, doorbell controls, local aperture/base/mask registers, data-cache aperture windows, and GFX RS64 interrupt/state registers.
- Cache/channel decode blocks:
  - `gc_gl1dec`, base `0x33400`, with GL1 arb/status and UTCL0 controls.
  - `gc_chdec`, base `0x33600`, with channel arbitration, credits, status, and clock-gating controls.
  - `gc_gl2dec`, base `0x33800`, with GL2 control, address-match, writeback/invalidate, stall, and priority registers.
  - `gc_gl1hdec`, base `0x33900`, with GL1H arbitration/credit/burst controls.
- Performance counter data block `gc_perfddec`, base `0x34000`, defining many `*_PERFCOUNTER*_LO/HI` registers for CP, GRBM, GE, PA, SPI, PC, SQ/SQG, SX, GDS, TA/TD/TCP, GL1/GL2, CH, CB/DB, RLC/RMI/GCR, UTCL1, GUS, etc.
- Performance counter selection/control block `gc_perfsdec`, base `0x36000`, defining `*_PERFCOUNTER*_SELECT`, `SELECT1`, mode/control/filter registers, SQ thread trace registers, and RLC SPM/perfmon registers.
- RTAVFS/GRTAVFS blocks around `0x4b00` and `0x4b40`, defining register address/data/control/status plus target frequency/voltage, reset, PSM, and clock controls.
- CP hypervisor/microcode-visible block `gc_cphypdec`, base `0x3e000`, including aliases for PFP/ME/MEC microcode address/data registers and instruction/data-cache base/bound registers.
- RLC block `gc_rlcdec`, base `0x3b000`, beginning at `regRLC_CNTL` and continuing through timers, interrupts, microcode control, clock counters, doorbells, clock/power-gating controls, and status registers. The chunk ends mid-definition at `regRLC_SERDES_R...`, so the visible RLC section is incomplete.

Dependencies are implicit rather than expressed in this chunk. There are no visible includes, structs, functions, or enums. Consumers are expected to be other AMDGPU DRM source files or generated register helpers that include this header and combine these offsets with base-index logic and register read/write macros. The repeated `*_BASE_IDX` constants are part of that integration contract.

Several symbols intentionally alias the same offset. Examples visible here include `regCP_HYP_PFP_UCODE_ADDR` and `regCP_PFP_UCODE_ADDR` at `0x5814`, `regCP_HYP_ME_UCODE_ADDR`, `regCP_ME_RAM_RADDR`, and `regCP_ME_RAM_WADDR` at `0x5816`, plus MES/MEC aliases such as `regCP_MES_IC_BASE_LO` and `regCP_MES_MIBASE_LO`. These aliases likely reflect different naming contexts for the same hardware register; edits must preserve them if downstream code uses either spelling.

Main risks are hardware accuracy and generated-header drift. A single wrong offset or missing alias can break GPU initialization, firmware loading, performance counter programming, tracing, power management, virtualization, or debug paths. The chunk provides offsets only, not bit masks or field meanings, so correct use depends on companion mask/shift headers or hardware documentation not visible here. Because the source is partial and ends abruptly, no conclusions should be drawn about header guards, generation metadata, later RLC registers, or final file structure.

Study notes: read this file as a register map, not normal handwritten logic. Track each address-block comment, offset range, and alias set. For code navigation, search for specific macro names such as `regCP_MES_IC_BASE_LO`, `regSQ_THREAD_TRACE_CTRL`, `regRLC_SPM_PERFMON_CNTL`, or `regCP_PFP_UCODE_ADDR` to find the driver paths that program firmware, collect perf counters, or configure tracing/power features.

### Chunk 5: `chunk-f7ebb46a77ff-00005-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_offset.h`

This chunk is the tail of an AMD GPU GC 11.0.0 register-offset header. It defines C preprocessor constants mapping symbolic register names to numeric register offsets, plus `_BASE_IDX` macros for many MMIO registers. There are no functions, structs, or executable logic; this file is consumed by driver code that needs stable symbolic names for hardware register access.

Important visible symbols are organized by `addressBlock` comments. The initial partial block continues RLC-related registers around `0x4c5a-0x4e17`, covering SerDes data/control, GPM scratch/general registers, SRM index/data/status, UTCL1 errors/status, clock counters, RLCV/RLCP/XT doorbells, SPP shader profiling, residency counters, interrupt-handler client status, XT core controls, SMU command/message registers, and IMU bootload/reset registers. The first visible line is truncated (`D_DATA_0 0x4c5a`), so the macro name and `#define` are not fully available in this chunk.

`gc_rlcsdec` has base address `0x3b980` and defines `regRLC_RLCS_*` offsets from `0x4e60` through `0x4fff`. These include decoder start/end, exception registers, CGCG and deep-sleep controls, GPM status, IOV scheduling/status, WGP status/readback, CP/SPM/SDMA interrupt controls and info, bootload status, power brake controls, general-purpose registers, auxiliary registers, GCR data/status, UTCL2 control, RLC/IMU message channels, telemetry, RAM access registers, and memory power controls. `regRLC_GPM_STAT` and `regRLC_RLCS_GPM_STAT` intentionally alias the same offset `0x4e6b`.

`gc_pfvfdec_rlc` at base `0x2a600` defines low offsets `0x0980-0x0992` for RLC safe mode, SPM counters/control/interrupts, CSIB address/length, CP scheduler and EOF interrupt state, and spare/PACE/RLCV interrupt registers. `gc_pwrdec` at base `0x3c000` defines clock/power-gating controls for TCC, GS/NGG, PA, SC, SQ, TA, DB, CB, CP/CPF/CPC, RLC, GL1/GL2, PH, LDS, CHC/CHCG, and related ICG/MGCG override controls.

`gc_hypdec` at base `0x3e000` contains hypervisor/SR-IOV-facing registers: GFX pipe priority, GRBM shadow-register select/data, IH cookie and remap controls, VF enable/config/mask/doorbell status, SDMA status/busy state, scheduling and VM busy status, interrupt force/clear/disable/stat, microcode checksums, ucode/IRAM/DRAM/scratch access windows, global timestamp offsets, pipe steering, user-visible shader/primitive/RB/TCC configuration, and SDMA0-7 IOV status/busy registers.

`gc_pspdec` at base `0x3f000` exposes PSP/security-related debug/index windows for CP MES/MEC/GFX RS64, GRBM security/CAM access, and `regRLC_FWL_FIRST_VIOL_ADDR`. `gc_gfx_imu_gfx_imudec` at base `0x38000` defines extensive GFX IMU registers: C2P messages `0-47`, access controls, power-management IRQ/mutex, RLC command/data/status paths, SOC request registers, telemetry, scratch registers, timestamp offsets, interrupt controller registers, clock/doorbell/DPM controls, RAM access, fence logging, core status/control, reset/isolation controls, timers, fuse control, and D/I RAM access. `gc_gfx_imu_gfx_imu_pspdec` at base `0x3fe00` adds IMU RLC bootloader address/size and I-RAM access registers.

The final indirect blocks use `ix*` names instead of `reg*`, indicating indexed register spaces rather than direct MMIO-style register constants. `gccacind` defines GC CAC accumulator and LUT/perf-counter indices, including many unit-specific accumulators for CP, EA, UTCL2, GDS, GE, GL2C, PH, SDMA, CHC, GUS, and RLC. `secacind` only exposes `ixSE_CAC_ID` and `ixSE_CAC_CNTL`. `grtavfsind` defines a dense sequence `ixRTAVFS_REG0` through `ixRTAVFS_REG194`. `sqind` defines SQ debug and wave-state indices such as wave mode/status, trap status, GPR/LDS allocation, PC, scratch, HW IDs, scheduler mode, shader cycles, TTMP registers, `M0`, and `EXEC_LO/HI`.

Dependencies are purely preprocessor-level: consumers must include this header and use the exact macro names with whatever register read/write helpers exist elsewhere. The visible file depends on no local types or functions. The closing `#endif` confirms this chunk ends the header, but the opening include guard and earlier register definitions are outside this chunk.

Primary risks are hardware-contract risks: changing any numeric offset, alias, or `_BASE_IDX` value can break low-level GPU initialization, power management, virtualization, interrupt handling, debugging, or firmware/IMU/RLC communication. Duplicate aliases should be treated as intentional unless checked against the full generated register database. The chunk boundary truncation means the first visible register cannot be safely referenced from this excerpt alone. Study this file as generated hardware ABI data: look for address-block grouping, `reg*` versus `ix*` naming, repeated indexed ranges, and same-offset aliases rather than control flow.
