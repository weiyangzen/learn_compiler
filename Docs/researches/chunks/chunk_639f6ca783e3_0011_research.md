# Chunk Research: chunk_639f6ca783e3_0011

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_sh_mask.h`
Line range: 24646-27099

## Scope

This chunk is a generated-style AMD GC 9.4.3 register mask header slice. It contains only C preprocessor `#define` constants for register field shifts and masks; there are no functions, structs, enums, variables, executable statements, or local algorithms in this range.

The visible API is the macro naming contract used by AMDGPU register programming code:

- `<REGISTER>__<FIELD>__SHIFT` gives the starting bit position of a register field.
- `<REGISTER>__<FIELD>_MASK` gives the pre-shifted bit mask for that field.

The range contains 2,155 `#define` lines across 285 visible register names. It starts in the middle of `GRBM_PERFCOUNTER0_SELECT`, after earlier field shifts/masks were defined in the previous chunk, and ends after only the `RLC_SRM_INDEX_CNTL_ADDR_0__ADDRESS__SHIFT` macro for the next register is visible.

## API Surface

The first section completes global graphics register-bus performance counter selection and then defines many per-block performance-counter selectors:

- `GRBM_PERFCOUNTER1_SELECT` and `GRBM_SE0_PERFCOUNTER_SELECT` through `GRBM_SE3_PERFCOUNTER_SELECT` expose `PERF_SEL` fields plus user-defined busy/clean masks for DB, CB, VGT, TA, SX, SPI, SC, PA, GRBM, CP, IA, GDS, BCI, RLC, TC, WD, UTCL2, EA, and RMI style units depending on the selector.
- `WD`, `IA`, `VGT`, `PA_SU`, `PA_SC`, `SPI`, `SQ`, `SX`, `GDS`, `TA`, `TD`, `TCP`, `TCC`, `TCA`, `CB`, `DB`, `RLC`, and `RMI` performance counter select registers expose repeated `PERF_SEL`, optional secondary `PERF_SEL1/2/3`, `CNTR_MODE`, `PERF_MODE`, and block-specific filter fields.
- `SQ_PERFCOUNTER0_SELECT` through `SQ_PERFCOUNTER15_SELECT` add shader-queue-specific `SQC_BANK_MASK`, `SQC_CLIENT_MASK`, `SPM_MODE`, `SIMD_MASK`, and `PERF_MODE` fields.
- `SQ_PERFCOUNTER_CTRL`, `SQ_PERFCOUNTER_MASK`, and `SQ_PERFCOUNTER_CTRL2` define shader performance-counter enable/trace controls and masks.
- `SPI_PERFCOUNTER_BINS` defines four min/max bin pairs packed into 4-bit nibbles.
- `CB_PERFCOUNTER_FILTER` defines optional filters by operation, format, clear, MRT, sample count, and fragment count.

The middle of the chunk defines RLC streaming/performance monitoring and virtualization-oriented counter access:

- `RLC_SPM_PERFMON_CNTL`, ring base low/high, ring size, segment size, mux select address/data, ring read pointer, segment threshold, and per-block sample-delay registers describe RLC streaming performance monitor buffer layout and sampling cadence.
- Per-block RLC SPM sample delays cover CPG, CPC, CPF, CB, DB, PA, GDS, IA, SC, TCC, TCA, TCP, TA, TD, VGT, SPI, SQG, SX, and RMI, plus a global max sample delay.
- `RLC_PERFMON_CNTL`, `RLC_PERFCOUNTER0_SELECT`, and `RLC_PERFCOUNTER1_SELECT` expose RLC local performance monitor state and selector fields.
- `RLC_GPU_IOV_PERF_CNT_*` defines enable/mode/reset controls and indexed VFID/CNT_ID read/write address/data fields for GPU IOV performance counter access.
- `RMI_PERFCOUNTER*` and `RMI_PERF_COUNTER_CNTL` expose RMI counter selector, mode, instance, slice, start/stop/enable/clear, and saturate behavior.

The chunk then moves through address-block-labeled UTCL2 and GDFLL areas:

- `ATC_L2_PERFCOUNTER0_CFG`, `ATC_L2_PERFCOUNTER1_CFG`, and `ATC_L2_PERFCOUNTER_RSLT_CNTL` define ATC L2 event range, mode, enable, clear, start/stop trigger, enable-any, clear-all, and stop-on-saturate fields.
- `MC_VM_L2_PERFCOUNTER0_CFG` through `MC_VM_L2_PERFCOUNTER7_CFG` and `MC_VM_L2_PERFCOUNTER_RSLT_CNTL` repeat the same pattern for VM L2 counters.
- `L2TLB_PERFCOUNTER0_CFG` through `L2TLB_PERFCOUNTER3_CFG` and `L2TLB_PERFCOUNTER_RSLT_CNTL` repeat it for L2 TLB counters.
- `GDFLL_EDC_HYSTERESIS_CNTL` and `GDFLL_EDC_HYSTERESIS_STAT` define max hysteresis, hysteresis count, and EDC status fields.

The final and largest section is RLC control/state:

- Core RLC control and status registers include `RLC_CNTL`, `RLC_STAT`, `RLC_SAFE_MODE`, `RLC_RLCV_SAFE_MODE`, `RLC_SMU_SAFE_MODE`, `RLC_RLCV_COMMAND`, `SMU_RLC_RESPONSE`, and timestamp/clock count registers.
- Power and clock-management fields include `RLC_MEM_SLP_CNTL`, `RLC_MGCG_CTRL`, `RLC_CGCG_CGLS_CTRL`, `RLC_CGCG_CGLS_CTRL_2`, `RLC_CGCG_RAMP_CTRL`, `RLC_CGTT_MGCG_OVERRIDE`, `RLC_PG_CNTL`, `RLC_PG_DELAY`, `RLC_PG_DELAY_2`, `RLC_PG_DELAY_3`, `RLC_AUTO_PG_CTRL`, dynamic/static PG status/request registers, and CU power-gating masks.
- GPM and load-balancing fields include timer interrupt/control/status registers, `RLC_GPM_THREAD_RESET`, `RLC_GPM_THREAD_PRIORITY`, `RLC_GPM_THREAD_ENABLE`, `RLC_GPM_STAT`, general-purpose data registers, scratch address/data, log controls, interrupt disable/force controls, and load-balance counter/mask/parameter registers.
- SERDES register access and busy tracking includes CU and non-CU master mask/busy registers, read pending/master index/data registers, write masks, `RLC_SERDES_WR_CTRL`, and write data. These fields identify SE, GC, GC_GFX, TC, EA, spare, BPM, SRBM override, address, and index controls.
- SRM/GPM transfer fields include `RLC_SRM_CNTL`, ARAM/DRAM address/data registers, `RLC_SRM_GPM_COMMAND`, `RLC_SRM_GPM_COMMAND_STATUS`, `RLC_SRM_RLCV_COMMAND`, and `RLC_SRM_RLCV_COMMAND_STATUS`.

## Control Flow

There is no runtime control flow in this chunk. The effective flow is compile-time substitution:

1. AMDGPU GC 9.4.3 code includes this mask header together with matching register address headers.
2. Consumers construct register values by shifting field values using `__SHIFT` and masking with `_MASK`.
3. Register access helpers elsewhere perform MMIO, indirect, packet, or firmware-mediated reads and writes.

Hardware sequencing is implied by field names but not implemented here. For example, counter enable/clear/start/stop fields, safe-mode command/response fields, RLC timer controls, SERDES read/write controls, SRM FIFO command/status fields, power-gating delays, clock-gating overrides, and busy/status fields all require ordering and polling in driver code outside this header.

## State Model

This file owns no C state. It describes bit-level views of mutable hardware state:

- Performance observation state: selector IDs, counter modes, sample modes, SPM ring base/size/segment settings, mux selections, per-block delays, trigger fields, clear/enable flags, and result selection for many graphics, memory, TLB, RLC, RMI, and shader units.
- RLC execution state: enable/step/retry/read-cache controls, busy flags for RLC subunits and threads, safe-mode handshakes, RLCV commands, SMU responses/messages, microcode control, GPM thread reset/priority/enable, timer state, and general-purpose scratch/log data.
- Power and clock state: memory light/deep sleep controls, clock-gating and medium-grain clock-gating controls, CGCG/CGLS ramp and delay settings, PG control/status/request bits, CU masks, always-on masks, max power-gated CU settings, and load-balancing counters.
- SERDES and SRM state: master masks and busy indicators for CU/non-CU masters, indexed SERDES read/write addressing/data, SRM ARAM/DRAM address/data, and command FIFO status for GPM and RLCV transfers.
- Virtualization/IOV counter state: VFID and counter ID indexed read/write windows plus enable/mode/reset controls.

The actual state lives in GPU registers. These macros are constant encodings that downstream code uses to mutate or observe that hardware state.

## Dependencies

Direct dependencies are limited to the C preprocessor. The macros are useful only when paired with matching GC 9.4.3 register-offset definitions, typically in sibling `*_offset.h` or generated ASIC register headers.

Downstream dependencies are conceptual and behavioral:

- AMDGPU register helpers must use compatible 32-bit register types and combine these masks with the correct register addresses.
- Performance-monitoring code must know legal event IDs and mode values for `PERF_SEL`, `PERF_MODE`, `CNTR_MODE`, trigger, selector, instance, slice, and SPM fields; this header only gives bit positions.
- RLC, SMU, SRM, SERDES, clock-gating, and power-gating consumers must provide safe hardware sequencing, polling, privilege checks, and quiescence rules.
- Address-block labels such as `xcd0_gc_utcl2_atcl2pfcntldec`, `xcd0_gc_utcl2_vml2pldec`, `xcd0_gc_utcl2_l2tlbpldec`, `xcd0_gc_gdflldec`, and `xcd0_gc_rlcpdec` imply the generated ASIC register database organization but do not themselves define C namespaces.

## Risks

- Boundary incompleteness: line 24646 starts after the beginning of `GRBM_PERFCOUNTER0_SELECT`, so earlier fields for that register must be recovered from the previous chunk. Line 27099 ends after only `RLC_SRM_INDEX_CNTL_ADDR_0__ADDRESS__SHIFT`, so the rest of that register belongs to the next chunk.
- Generated repetition risk: many performance-counter blocks repeat similar layouts with small width differences, such as 8-bit, 9-bit, or 10-bit `PERF_SEL` masks and swapped `PERF_MODE2/PERF_MODE3` positions in some `SELECT1` registers. Mechanical consumers should use exact macro names and masks instead of assuming all units share one layout.
- High-bit signedness risk: masks use an `L` suffix, including values such as `0x80000000L`, `0xF0000000L`, `0xFFFF0000L`, and `0xFFFFFFFFL`. Callers should keep operations in unsigned 32-bit register types to avoid signed conversion surprises.
- Reserved/debug/ECO field risk: many RLC, clock-gating, SERDES, and performance-monitoring registers include `RESERVED`, spare, or low-level control fields. Writing non-reset values without ASIC-specific guidance can affect firmware, power management, or register-bus access.
- Sequencing risk: enable, reset, clear, start/stop, safe-mode command, SERDES write/read, SRM command FIFO, RLC thread, and power-gating controls are hardware-sensitive. The macros do not enforce polling of busy/status bits or ordering around firmware/SMU interactions.
- Counter programming risk: event selector and trigger fields are encoded but legal event IDs, filter meanings, overflow behavior, and saturation policies are not present here. Incorrect programming can silently collect meaningless data or disturb profiling sessions.
- Virtualization risk: GPU IOV fields expose VFID-indexed counter access. Consumers must ensure privilege and VF isolation outside this header.
- Naming irregularity risk: fields such as `*_MASK_MASK`, `BUSY_BUSY`, `RLC_SPM_INT_CNTL__RLC_SPM_INT_CNTL`, and numbered variants such as `TC0_1_MASTER_MASK` are generated names with repeated words. Any code-generation or search logic must preserve exact spelling.

## Unresolved Cross-Chunk References

- The previous chunk must provide the start of `GRBM_PERFCOUNTER0_SELECT`, including the register comment and earlier field definitions before `PA_BUSY_USER_DEFINED_MASK_MASK`.
- The next chunk must provide the remaining `RLC_SRM_INDEX_CNTL_ADDR_0` definitions, likely its address mask and reserved field, plus subsequent SRM index-control address registers.
- Whole-file synthesis should correlate this mask header with the matching GC 9.4.3 offset header so each field macro can be tied to an actual register address.
- Runtime usage and safe sequencing for RLC safe mode, SMU messages, SRM commands, SERDES access, power/clock gating, GPU IOV counters, and performance-monitoring setup must be resolved in AMDGPU source files that consume these macros.
