# Chunk Research: chunk_e83f9db18c8e_0012

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_sh_mask.h`  
Line range: 27321-29925

## Scope

This chunk is a generated AMD GC 10.1.0 register shift/mask header slice. It contains only preprocessor `#define` constants plus register/address-block comments; there are no C functions, structs, enums, executable statements, or conditional compilation directives in the requested range.

The slice starts mid-register at the final mask definitions for `CP_WAIT_SEM_ADDR_HI`, then covers command-processor DMA/coherency, indirect-buffer, command-buffer, draw/dispatch, index, GDS, streamout, geometry, PA/SQ/SQC/TA/DB/GDS, SPI remap, MES, GUS, GL1, CH, and the beginning of GL2 cache/register-field definitions. It ends inside `GL2C_LB_DATA0`, after `GL2C_LB_DATA0__DATA__SHIFT` but before that register's mask.

## APIs And Exports

The exported API surface is a set of global C preprocessor macros naming bit positions and bit masks for GC 10.1.0 MMIO register fields. The generated naming convention is:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

The chunk contributes 2,136 `#define` lines. The macros have no type safety or linkage; they are expanded by consumers that pack, unpack, or describe register fields for AMDGPU register access helpers and command processor setup code. They depend on corresponding register-address macros from the paired GC 10.1.0 address header; this file alone names fields but does not provide MMIO offsets.

## Register Groups

The first section continues command-processor definitions:

- `CP_DMA_PFP_CONTROL` and `CP_DMA_ME_CONTROL` define DMA source/destination selection, cache policy, volatile flags, and memory-log clear fields for PFP and ME paths.
- `CP_COHER_*` and `CP_ME_COHER_*` define coherency base/size/status and action-enable masks for TC/TCL1/CB/DB/SH cache maintenance.
- `CP_DMA_ME_*` and `CP_DMA_PFP_*` define source/destination address low/high words, command byte counts, address-increment controls, RAW wait, and write-combine disable bits.
- `CP_PFP_IB_CONTROL`, `CP_RB_OFFSET`, `CP_IB*_*`, `CP_CE_IB*_*`, command-buffer size/base registers, `CP_APPEND_*`, `CP_DB_*`, and `CP_CE_DB_*` describe ring, indirect-buffer, constant-engine, stream, and doorbell command buffer state.
- `CP_EOP_DONE_*`, `CP_*_COMPLETION_STATUS`, `CP_PRED_NOT_VISIBLE`, metadata base, indirect draw/dispatch addresses, index base/type, sample status, and GDS backup fields support packet completion, metadata, command submission, indexed draw, dispatch, and predicate/status plumbing.

The graphics pipeline and shader-visible state section includes:

- `RLC_GPM_PERF_COUNT_*` and `GRBM_GFX_INDEX` fields for graphics power/performance counts and SE/SA/instance targeting.
- `VGT_*`, `GE_*`, `WD_*`, and `IA_MULTI_VGT_PARAM_PIPED` fields for primitive type, index type, streamout filled sizes, vertex/index bounds and offsets, tessellation/offchip parameters, draw DMA first index, work distributor buffer bases, geometry control/user VGPRs, stereo control, PC allocation, and user VGPR enable.
- `PA_SC_*` and `PA_SU_LINE_STIPPLE_VALUE` fields for line stipple, screen extents, trap-screen coordinates, occurrence counts, and enable bits.
- `SQ_THREAD_TRACE_USERDATA_0` through `_7`, `SQC_CACHES`, `SQC_WRITEBACK`, and `TA_CS_BC_BASE_ADDR*` fields for shader trace user data, scalar cache controls/writeback, and texture address base state.
- `DB_OCCLUSION_COUNT*`, `DB_ZPASS_COUNT*`, and extensive `GDS_*` read/write/burst/atomic/GWS/OA fields for depth-count queries, global data share reads/writes, atomic operations, global wave sync resources, and ordered append state.
- `SPI_CONFIG_CNTL*_REMAP` and `SPI_WAVE_LIMIT_CNTL_REMAP` remap SPI configuration and wave-limit controls.

The `gc_cprs64dec` address block covers MES microcontroller state:

- Program counter, interrupt routine, trap vector, control, pipe priority counts, individual pipe priorities, header dump, machine interrupt enable/interrupt state, scratch index/data, instruction pointer, machine scratch/status/EPC/cause/bad-address/IP/cycle/time/instret/ISA/vendor/arch/implementation/hart fields.
- Data-cache base/op controls, machine time compare, process quantum per pipe, doorbell controls, general-purpose register pairs `CP_MES_GP0` through `CP_MES_GP9`, debug-module index/data/control/info, halt notification, trigger select/data registers, debug CSR/PC/scratch, and perfcount control.

The `gc_gusdec` address block defines GUS arbitration, priority, credit, performance, error, and L1 counter fields:

- IO and DRAM combine flush/read-write enable timers; per-group priority aging rate, age coefficient, queuing coefficient, fixed priority, urgency coefficient/mode, and quantum thresholds.
- Group burst, SDP arbitration final/QoS/credits/tag/VCC/VCD reserve/request controls, miscellaneous controls, latency sampling, performance counter result/configuration, error status, misc2, backdoor credit counters, SDP enable, channel/SA L1 command/data in/out counters, and write-response FIFO control.

The final blocks start lower-level cache/channel controls:

- `gc_gl1dec`: `GL1_ARB_CTRL`, `GL1_DRAM_BURST_MASK`, `GL1_ARB_STATUS`, `GL1_DRAM_BURST_CTRL`, `GL1_PIPE_STEER`, `GL1C_CTRL`, and `GL1C_STATUS`.
- `gc_chdec`: `CH_ARB_CTRL`, `CH_DRAM_BURST_MASK`, `CH_ARB_STATUS`, `CH_DRAM_BURST_CTRL`, `CH_PIPE_STEER`, `CH_VC5_ENABLE`, `CHC_CTRL`, `CHC_STATUS`, `CHCG_CTRL`, and `CHCG_STATUS`.
- `gc_gl2dec`: `GL2C_CTRL`, `GL2C_CTRL2`, status, address match, writeback/invalidate done, soft reset, compression/metadata control, MDC prefetch flag timer, `GL2C_CTRL3`, load-balance counter control, and the first shift for `GL2C_LB_DATA0`.

## Control Flow

There is no local control flow. Runtime behavior is produced by downstream driver code that uses these constants in register reads, writes, polling loops, and packed command/register-field tables:

1. A caller selects a GC 10.1.0 register address from the paired address header.
2. The caller uses the `__SHIFT` and `_MASK` macro pair to insert or extract a field value.
3. Hardware observes the MMIO write or updates a status register, and driver code may poll completion/status bits or acknowledge interrupts/events with subsequent writes.

The main implied flows are CP DMA programming, command buffer and indirect buffer setup, coherency/cache flush and invalidate sequencing, draw/dispatch/index configuration, GDS read/write/atomic operations, DB query counter reads, MES trap/interrupt/debug state management, GUS QoS/arbitration tuning, and GL1/CH/GL2 cache/channel control and status polling.

## State

This chunk stores no runtime state in software. It describes hardware-backed state in GC MMIO registers.

Important state modeled by the macros includes:

- Address and size state for DMA, coherency windows, metadata, indirect draw/dispatch buffers, index buffers, command buffers, doorbells, GDS backup, TA base address, and WD buffers.
- Command and control state such as DMA byte counts and address controls, CP coherency action enables, PFP load/register enable bits, IB enable, EOP done controls, draw/dispatch/index type state, GE/VGT/tessellation controls, SPI remap, and cache reset/clock/arb controls.
- Status and counter state such as CP coherency status, DMA read tags, completion statuses, sample status, RLC performance counts, streamout filled sizes, DB occlusion/ZPASS counters, GDS atomic completion/readback, GUS performance/error/credit/L1 counters, GL1/CH busy/stall state, and GL2 status/writeback-invalidate done bits.
- MES architectural/debug state including machine status, interrupt pending/enable, exception cause/address, counters/timers, debug CSR/PC/scratch, triggers, and general-purpose register windows.

## Dependencies

Direct dependencies are the matching GC 10.1.0 register address header and the AMDGPU register access macros/helpers that combine addresses with shift/mask constants. This chunk does not include definitions for register offsets, register semantics such as write-one-to-clear, or legal field values.

The macros are also implicitly tied to GC 10.1.0 hardware layout and generated-header provenance. Consumers must use them only with matching ASIC blocks. Similar names exist in other GC-generation headers, so include ordering and per-ASIC selection matter.

## Risks

- **Generated-header integrity:** A single incorrect shift or mask can silently write the wrong hardware bits, causing command submission, coherency, cache, GDS, MES, or arbitration failures.
- **Boundary incompleteness:** The chunk begins after the first `CP_WAIT_SEM_ADDR_HI` shifts and masks and ends before `GL2C_LB_DATA0__DATA_MASK`; complete register documentation requires adjacent chunks.
- **High-bit literal handling:** Many masks use high bits or full 32-bit coverage with `L` suffixes, including `0x80000000L`, `0xE0000000L`, and `0xFFFFFFFFL`. Consumers should keep operations in unsigned 32-bit register types.
- **Repeated layout drift:** Several groups repeat similar fields across PFP/ME, IO/DRAM, read/write, channel/SA, and low/high register pairs. Manual edits or partial regeneration could leave one instance inconsistent while names still compile.
- **Semantic opacity:** Names expose bit placement but not access rules. The same macro form is used for enable, reset, sticky status, counter, interrupt, debug, timer, and address fields, so callers need the register specification or existing driver flow to know read/write/ack/poll behavior.
- **Cross-generation collision:** These unscoped macros can collide with or be confused for same-named fields in other ASIC headers if multiple generations are included in the same translation unit.

## Unresolved Cross-Chunk References

- The preceding chunk is needed for the start of `CP_WAIT_SEM_ADDR_HI`, including `SEM_ADDR_HI`, `SEM_USE_MAILBOX`, and the shift definitions whose final masks appear at lines 27321-27323.
- The following chunk is needed for `GL2C_LB_DATA0__DATA_MASK`, `GL2C_LB_DATA1` and later GL2 load-balance/performance counter definitions.
- The paired GC 10.1.0 register address header is required to map every field macro in this chunk to MMIO offsets.
- Legal enumerated values, reset defaults, access permissions, write-one-to-clear behavior, and hardware sequencing constraints are not visible in this generated shift/mask slice.
- Full runtime behavior for CP DMA/coherency, draw/dispatch setup, GDS atomics, MES firmware/debug state, GUS QoS, and GL1/CH/GL2 cache controls is implemented in other AMDGPU driver files outside this chunk.
