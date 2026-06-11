## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_sh_mask.h`

This chunk is a generated AMD GPU register bitfield-mask header for GC 11.0.0 graphics-core registers. It contains only preprocessor macros defining bit shifts and masks for performance counters, perf-counter selection/control registers, draw-window controls, GRBM busy masks, SQ/SQG thread tracing, and related GPU profiling/debug hardware configuration.

Important symbol patterns:
- Counter value registers: many `*_PERFCOUNTER*_LO/H​​I__PERFCOUNTER_LO/H​​I_{SHIFT,MASK}` macros map full 32-bit low/high counter words, usually shift `0x0`, mask `0xFFFFFFFFL`.
- Counter select registers: repeated layouts such as `*_PERFCOUNTER*_SELECT`, `*_SELECT1` define packed event selectors and modes:
  - `PERF_SEL`, `PERF_SEL0..3`: commonly 9- or 10-bit event IDs.
  - `CNTR_MODE`, `PERF_MODE`, `SPM_MODE`: upper-nibble mode fields.
- Global/per-block perfmon control:
  - `CP_PERFMON_CNTL` controls perfmon and SPM state/sample enable.
  - `CPG/CPC/CPF_*` counters and latency/window selectors configure command processor sub-block measurements.
- GRBM selection:
  - `GRBM_PERFCOUNTER{0,1}_SELECT` and `_HI` expose busy/clean masks for blocks such as DB, CB, CP, GDS, TCP, GE, UTCL2, EA, RMI, SDMA, PH, PMM, GUS.
  - `GRBM_SE0..SE6_PERFCOUNTER_SELECT` define per-shader-engine busy masks.
- SQ/SQG:
  - `SQ_PERFCOUNTER0..15_SELECT` and `SQG_PERFCOUNTER0..7_SELECT` use narrower `PERF_SEL_MASK` values (`0x000001FFL`) plus `SPM_MODE`/`PERF_MODE`.
  - `SQ_PERFCOUNTER_CTRL`, `SQG_PERFCOUNTER_CTRL`, and `*_CTRL2` enable shader-stage filtering, ME pipe disables, force enable, and VMID masks.
- Thread trace:
  - `SQ_THREAD_TRACE_BUF{0,1}_BASE/SIZE`, `SQ_THREAD_TRACE_CTRL`, `MASK`, `TOKEN_MASK`, `WPTR`, `STATUS`, `STATUS2`, and draw/marker/dropped counters define SQ thread-trace buffer placement, filtering, status, and event counters.
- TCP filtering:
  - `TCP_PERFCOUNTER_FILTER`, `FILTER2`, and `FILTER_EN` define detailed filters for buffer/flat/dim/data format/num format/sw mode/sample count/opcode/cache-policy/compression/request mode fields.

Dependencies are implicit C preprocessor use only. This header depends on consumers using companion register-address definitions and standard bitfield helper conventions, but this chunk itself defines no functions, types, includes, or runtime logic.

Integration role: these macros are ABI-adjacent hardware-interface constants used by AMDGPU kernel code to compose MMIO register values safely and read back packed hardware fields. They are especially relevant for profiling, performance monitor setup, SQ thread tracing, and low-level GPU diagnostics on GC 11.0.0 ASICs.

Risks:
- The file appears machine-generated and highly repetitive; manual edits are risky because a single wrong mask/shift silently misprograms hardware.
- Several register layouts are similar but not identical, e.g. `SQ` uses 9-bit `PERF_SEL` while many other blocks use 10-bit masks.
- Some fields occupy high bits such as `0x80000000L`; consumers must use unsigned-width-safe operations to avoid sign/extension surprises.
- This chunk starts and ends mid-file, so surrounding include guards, naming context, and adjacent definitions are not visible.

Study notes:
- Treat macro names as `REGISTER__FIELD__SHIFT/MASK`.
- Pair each `*_SELECT` register with its corresponding `*_PERFCOUNTER*_LO/H​​I` value registers.
- For programming counters, identify event select field width first, then mode fields, then any enable/filter register needed for that block.
- For tracing, study `SQ_THREAD_TRACE_CTRL`, `MASK`, `TOKEN_MASK`, and buffer base/size registers together; they form one configuration surface.
