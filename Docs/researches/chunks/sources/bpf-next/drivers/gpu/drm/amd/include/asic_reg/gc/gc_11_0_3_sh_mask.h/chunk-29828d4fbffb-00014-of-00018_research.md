## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield header for GC 11.0.3. It defines `*_SHIFT` and `*_MASK` macros for graphics/cache/performance-monitoring registers. There is no executable logic here; consumers use these constants to pack, extract, and update hardware register fields safely.

Important visible areas:

- `GL2C_*` and `GL2A_*`: L2 cache/control and arbitration fields, including metadata coherency, hash modes, writeback behavior, priority routing, throttling, address matching, and low-bandwidth counter selection/control.
- `GL1H_*`: GL1H arbitration, burst, credit, and status masks.
- `gc_perfddec`: performance counter data registers for many GC blocks: `CPG`, `CPC`, `CPF`, `GRBM`, `GE`, `PA_SU`, `PA_SC`, `SPI`, `PC`, `SQ`, `SQG`, `SX`, `GCEA`, `GDS`, `TA`, `TD`, `TCP`, `GL2C`, `GL2A`, `GL1C`, `CHC`, `CB`, `DB`, `RLC`, `RMI`, `GCR`, `UTCL1`, etc. Most data registers expose full-width `0xFFFFFFFFL` low/high counter fields.
- `gc_perfsdec`: performance counter select/control registers, including `*_PERFCOUNTER*_SELECT`, `*_SELECT1`, `CP_PERFMON_CNTL`, latency-stat selectors, draw-window filtering, GRBM busy-mask selectors, SQ/SQG perf controls, and SQ thread trace registers.
- `SQ_THREAD_TRACE_*`: buffer base/size, trace control, masks, token filtering, write pointer, status, counters, and dropped-counter fields.
- `TCP_PERFCOUNTER_FILTER*`: filter values and enables for texture/cache performance sampling fields such as buffer, flat, dimension, data/number format, swizzle mode, samples, opcode type, cache policy flags, compression, and request mode.

Dependencies are implicit C preprocessor consumers in AMDGPU driver code. The macros depend on matching register address definitions elsewhere, likely sibling `*_d.h` or `*_offset.h` headers, but this chunk only provides bit positions and masks. Integration role is ABI/hardware-interface critical: incorrect values would cause wrong MMIO programming, broken performance counters, invalid tracing setup, or GPU instability.

Risks:

- The file is mechanically repetitive, so manual edits are high risk. A one-bit error in a mask or shift silently changes hardware behavior.
- Some fields are multi-bit and require both shift and mask discipline, e.g. `GL2C_CTRL3__WB_OPT_BURST_MAX_COUNT_MASK`, `CPG_PERFCOUNTER0_SELECT__PERF_SEL1_MASK`, `SQ_THREAD_TRACE_CTRL__HIWATER_MASK`.
- Several register families have near-identical layouts but not always identical masks, e.g. GRBM global vs per-SE selectors, PA_SC simple selectors vs richer `PA_SC_PERFCOUNTER0_SELECT`.
- The provided chunk starts mid-definition and ends truncated at `#defi`, so file-level include guards, provenance comments, and trailing definitions are not visible.

Study notes: read these macros as hardware schema, not hand-written driver logic. The naming convention is `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD_MASK`. Register programming code typically clears `FIELD_MASK`, then ORs `(value << FIELD__SHIFT) & FIELD_MASK`. For performance work, map each `*_PERFCOUNTER*_SELECT` register to its matching `*_PERFCOUNTER*_LO/HI` data register and check whether the block also has global enable/control registers such as `CP_PERFMON_CNTL`, `SQ_PERFCOUNTER_CTRL`, or `SQG_PERFCOUNTER_CTRL`.
