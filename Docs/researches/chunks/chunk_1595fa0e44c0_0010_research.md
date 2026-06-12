# Chunk Research: chunk_1595fa0e44c0_0010

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_sh_mask.h`
Line range: 22314-24761

## Scope

This chunk is a generated-style slice of the AMD GC 9.2.1 shift/mask header. It contains C preprocessor constants only: `__SHIFT` values and pre-positioned `_MASK` values for fields in graphics-core hardware registers. There are no functions, structs, enums, variables, branches, loops, or executable statements in this range.

The requested range contains 2,156 `#define` lines and 286 visible register/address-block comments. It starts inside the already-open `CPF_PERFCOUNTER1_SELECT` group and ends inside the `RLC_GPM_INT_FORCE_TH0` group.

Major visible areas:

- CP, CPF, CPG, CPC, GRBM, WD, IA, VGT, PA, SPI, SQ, SX, GDS, TA, TD, TCP, TCC, TCA, CB, DB, RMI, ATC L2, and MC VM L2 performance-counter selection/control fields.
- RLC SPM perfmon ring, segment, mux-select, sample-delay, memory-client, interrupt, and global control fields.
- `gc_utcl2_atcl2pfcntldec`, `gc_utcl2_vml2pldec`, and the beginning of `gc_rlcpdec` address-block comments.
- RLC control/status/safe-mode, memory sleep, SMU/RLCV communication, timers, load balancing, clock counting, power gating, clock gating, SERDES access, scratch/general-purpose, and logging fields.

## API Surface

The exported API is the macro namespace consumed by AMDGPU register-access code:

- `<REGISTER>__<FIELD>__SHIFT` gives the starting bit position for a register field.
- `<REGISTER>__<FIELD>_MASK` gives the already-shifted bit mask for that field.

Performance monitor groups dominate the first half of the chunk. Common layouts include:

- `*_PERFCOUNTER*_SELECT` fields for event selection and counter mode. Many blocks pack `PERF_SEL`/`CNTR_SEL` at bits `0x0` and `0xa`, `CNTR_MODE` or `SPM_MODE` around bit `0x14`, and `PERF_MODE*` or `CNTR_MODE*` fields at bits `0x18` and `0x1c`.
- `*_PERFCOUNTER*_SELECT1` fields that expose secondary event selectors, commonly `PERF_SEL2`, `PERF_SEL3`, `PERF_MODE3`, and `PERF_MODE2`.
- SQ counter selectors `SQ_PERFCOUNTER0_SELECT` through `SQ_PERFCOUNTER15_SELECT`, with `SQC_BANK_MASK`, `SQC_CLIENT_MASK`, `SPM_MODE`, `SIMD_MASK`, and `PERF_MODE`.
- Window, latency, and filter registers such as `CPF_TC_PERF_COUNTER_WINDOW_SELECT`, `CPG_TC_PERF_COUNTER_WINDOW_SELECT`, `CPF/CPG/CPC_LATENCY_STATS_SELECT`, `CB_PERFCOUNTER_FILTER`, and `SPI_PERFCOUNTER_BINS`.
- UTCL2 performance blocks: `ATC_L2_PERFCOUNTER0/1_CFG`, `ATC_L2_PERFCOUNTER_RSLT_CNTL`, `MC_VM_L2_PERFCOUNTER0_CFG` through `MC_VM_L2_PERFCOUNTER7_CFG`, and `MC_VM_L2_PERFCOUNTER_RSLT_CNTL`.

RLC-oriented APIs in the latter part expose:

- SPM ring programming: `RLC_SPM_PERFMON_CNTL`, ring base low/high, ring size, segment size, mux-select address/data, ring read pointer, segment threshold, sample delay maximum, and per-block sample-delay registers.
- RLC perfmon and IOV perf counter access: `RLC_PERFMON_*`, `RLC_PERFCOUNTER0/1_SELECT`, and `RLC_GPU_IOV_PERF_CNT_*`.
- Core RLC controls and status: `RLC_CNTL`, `RLC_STAT`, `RLC_SAFE_MODE`, `RLC_RLCV_SAFE_MODE`, `RLC_SMU_SAFE_MODE`, `RLC_RLCV_COMMAND`, and `SMU_RLC_RESPONSE`.
- Timers, counters, and clocks: `RLC_GPM_TIMER_INT_0` through `_3`, `RLC_GPM_TIMER_CTRL`, `RLC_GPM_TIMER_STAT`, reference timestamp registers, GPU clock count registers, `RLC_CLK_COUNT_*`, and `RLC_CAPTURE_GPU_CLOCK_COUNT`.
- Power and clock management: `RLC_MEM_SLP_CNTL`, `RLC_MGCG_CTRL`, `RLC_PG_CNTL`, `RLC_CGTT_MGCG_OVERRIDE`, `RLC_CGCG_CGLS_CTRL`, `RLC_CGCG_RAMP_CTRL`, `RLC_AUTO_PG_CTRL`, and power-gating masks/status/delay fields.
- SERDES and scratch/logging access: `RLC_SERDES_*`, `RLC_GPM_GENERAL_0` through `_7`, `RLC_GPM_SCRATCH_ADDR/DATA`, `RLC_GPM_LOG_SIZE`, `RLC_GPM_LOG_CONT`, and the boundary-started `RLC_GPM_INT_FORCE_TH0`.

These macros are field metadata, not register offsets. The matching offset/base-index definitions live in companion GC 9.2.1 register-address headers.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is the generated register-map order:

1. Finish `CPF_PERFCOUNTER1_SELECT` masks from a group started before the chunk.
2. Define a large sequence of graphics-block performance monitor field masks and shifts.
3. Enter UTCL2 ATC L2 and VM L2 performance-counter address blocks.
4. Enter `gc_rlcpdec` and define RLC control/status, perfmon, power, timer, SERDES, scratch, and log field metadata.
5. Stop after the `RLC_GPM_INT_FORCE_TH0__FORCE__SHIFT` definition, before the matching mask.

Runtime sequencing is entirely in consumers. Driver code includes this header, combines these masks/shifts with offset macros, then reads or writes MMIO registers through AMDGPU register helpers. Hardware programming sequences such as enabling perfmon collection, programming SPM rings, entering RLC safe mode, sampling clock counters, or issuing SERDES reads/writes are not encoded here.

## State Model

The header itself stores no state. It names bitfields that map to mutable GPU hardware state when used by driver code:

- CP/CPC/CPF/CPG and graphics block perfmon state: selected events, secondary event selectors, counter modes, SPM modes, sample enables, result counter selection, start/stop triggers, clear bits, and enable bits.
- GRBM busy/clean user-defined mask state for graphics sub-blocks such as DB, CB, VGT, TA, SX, SPI, SC, PA, CP, IA, GDS, RLC, TC, WD, UTCL2, EA, and RMI.
- Draw-window state: object counters, high/low draw-window bounds, window masks, and disable/mode bits.
- SPM state: ring base, ring size, segment size, shader-engine and global mux-select programming windows, per-client sample delays, segment threshold, ring read pointer, memory-client attributes, and interrupt status/control.
- UTCL2 performance state: ATC L2 and MC VM L2 counter event ranges, modes, enable/clear bits, result selection, triggers, clear-all, enable-any, and stop-on-saturate behavior.
- RLC engine state: enable/step/retry/cache-disable controls, busy/status flags, safe-mode command/message/response fields, RLC/SMU/RLCV command exchange, memory sleep delays, GPM timers, load-balance counters, thread reset/priority/enable fields, microcode flags, and firewall violation address capture.
- Power/clock state: MGCG/CGCG/CGLS controls, power-gating requests/status/delays, CU mask state, clock counter run/reset/sample bits, and valid/resync status bits.
- SERDES state: read pending, read master index, read data windows, write masks, write control/data, CU and non-CU busy masks, and SRBM override controls.

Because these values correspond to hardware registers, state changes depend on consumer reads/writes and hardware side effects. The macros alone do not indicate read-only, write-one-to-clear, latch, timeout, or synchronization semantics.

## Dependencies

Direct compile-time dependencies are minimal: this range depends only on the C preprocessor and on consumers using the exact generated macro names. Important external dependencies are:

- Companion GC 9.2.1 offset/base-index headers that define `mm<REGISTER>` addresses corresponding to these field names.
- AMDGPU register helper macros/functions that combine an offset with a `__SHIFT` and `_MASK` pair to compose or decode MMIO values.
- Perfmon/SPM implementation code that knows valid event IDs, counter modes, start/stop trigger values, ring layout, and sample sequencing for CP, graphics blocks, UTCL2, and RLC.
- RLC control and power-management code that knows the safe order for RLC safe-mode handshakes, GPM timer use, clock/power-gating controls, SERDES read/write commands, and SMU/RLC message exchange.
- The upstream hardware register database or AMD hardware documentation, which is the source of truth for whether repeated block layouts and reserved masks are correct.

No Linux kernel functions, local C symbols, standard-library APIs, or runtime helpers are invoked directly by this chunk.

## Risks And Invariants

- Boundary incompleteness: line 22314 starts after the `CPF_PERFCOUNTER1_SELECT` comment and its earlier shift/mask definitions, so this chunk only contains the final three masks for that register. Line 24761 ends before `RLC_GPM_INT_FORCE_TH0__FORCE_MASK`.
- Shift/mask pairing is the core invariant. Complete fields should have both `__SHIFT` and `_MASK` definitions with matching register and field names; boundary groups must be resolved with neighboring chunks.
- Repetition risk is high. Many performance-counter groups differ only by block name, instance number, or selector width. A copied or generated error could silently route a counter to the wrong event or corrupt a neighboring selector.
- Width variation is significant. Similar-looking `PERF_SEL` fields use different masks, including 8-bit, 9-bit, and 10-bit selections. Consumers cannot assume a single perf-counter selector width across blocks.
- High-bit and full-width masks are common, including `0x80000000L` and `0xFFFFFFFFL`. Consumers should use unsigned register-width types to avoid sign-extension or truncation surprises.
- Several macros describe side-effect-prone fields such as `CLEAR`, `ENABLE`, `CLEAR_ALL`, `STOP_ALL_ON_SATURATE`, safe-mode `CMD`, SERDES `WRITE_COMMAND`/`READ_COMMAND`, clock-counter sample/reset bits, and interrupt status/control bits. The header does not encode whether fields are self-clearing, read-only, write-one-to-clear, or require polling.
- Reserved fields are exposed as named masks in many RLC registers. Consumers should avoid writing arbitrary values into reserved bits unless existing driver code intentionally preserves or programs them.
- Global macro namespace risk: including this ASIC-specific header alongside another ASIC-family shift/mask header with overlapping register names could cause redefinition conflicts or wrong field layouts.

## Unresolved Cross-Chunk References

- The beginning of `CPF_PERFCOUNTER1_SELECT` is before line 22314; previous chunk context is required for its register comment and `CNTR_SEL0`, `CNTR_SEL1`, `SPM_MODE`, `CNTR_MODE1`, and `CNTR_MODE0` shift definitions plus the first selector masks.
- The matching `RLC_GPM_INT_FORCE_TH0__FORCE_MASK` follows line 24761, along with `RLC_GPM_INT_FORCE_TH1` and later RLC SRM/control definitions.
- Address-offset definitions are outside this `_sh_mask` file and must be correlated with the companion GC 9.2.1 offset header for real MMIO access.
- Valid perfmon event IDs and legal mode values are not visible here; they must be resolved from hardware documentation or AMDGPU perfmon/SPM consumer code.
- RLC safe-mode, SMU message, power-gating, clock-count, SERDES, and SPM-ring programming sequences are not visible in this header and must be checked in RLC/AMDGPU implementation source files.
