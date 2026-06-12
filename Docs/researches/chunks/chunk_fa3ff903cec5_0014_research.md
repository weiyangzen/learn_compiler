# Chunk Research: chunk_fa3ff903cec5_0014

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_sh_mask.h`  
Line range: 32361-34948

## Scope

This chunk is part of a generated AMD GC 11.0.3 register bitfield header. It exports preprocessor constants only: each visible register field is represented as a `__SHIFT` macro and a matching `__MASK` macro. There are no functions, structs, inline helpers, branches, or runtime storage in this range.

The chunk starts in the middle of `GL2C_CTRL3`: fields before `IO_CHANNEL_ENABLE` are defined above the chunk. It ends exactly after `GDS_PERFCOUNTER0_SELECT1`; the next register group, `GDS_PERFCOUNTER1_SELECT1`, begins on the following line outside the chunk.

## API Surface

The public API is the set of C preprocessor names consumed by AMDGPU register access code. Callers combine these constants with register addresses from companion `*_d.h` headers and low-level MMIO helpers to build, mask, extract, or update hardware register values.

Visible macro families include:

- GL2 cache/control fields: `GL2C_CTRL3`, `GL2C_LB_CTR_CTRL`, `GL2C_LB_DATA0` through `GL2C_LB_DATA3`, `GL2C_LB_CTR_SEL0`, `GL2C_LB_CTR_SEL1`, `GL2C_CTRL4`, and `GL2C_DISCARD_STALL_CTRL`.
- GL2A arbitration/addressing controls: `GL2A_ADDR_MATCH_CTRL`, `GL2A_ADDR_MATCH_MASK`, `GL2A_ADDR_MATCH_SIZE`, `GL2A_PRIORITY_CTRL`, `GL2A_CTRL`, and `GL2A_RESP_THROTTLE_CTRL`.
- `gc_gl1hdec` fields: GL1H arbitration, credits, burst controls, and busy/status fields.
- `gc_perfddec` data registers: low/high counter result registers for CP, GRBM, GE, PA, SPI, PC, SQ, SQG, SX, GCEA, GDS, TA, TD, TCP, GL2, GL1, CH, CB, DB, RLC, RMI, GCR, PA_PH, UTCL1, CHA, and GUS blocks.
- TCP perf filters: `TCP_PERFCOUNTER_FILTER`, `TCP_PERFCOUNTER_FILTER2`, and `TCP_PERFCOUNTER_FILTER_EN`.
- `gc_perfsdec` select/control registers: perf counter selection macros for CP, GRBM, shader engines, GE, PA, SPI, PC, SQ/SQG, GCEA, SX, and GDS.
- SQ thread trace setup/status fields: `SQ_THREAD_TRACE_BUF0_BASE`, `SQ_THREAD_TRACE_BUF0_SIZE`, `SQ_THREAD_TRACE_BUF1_BASE`, `SQ_THREAD_TRACE_BUF1_SIZE`, `SQ_THREAD_TRACE_CTRL`, `SQ_THREAD_TRACE_MASK`, `SQ_THREAD_TRACE_TOKEN_MASK`, `SQ_THREAD_TRACE_WPTR`, `SQ_THREAD_TRACE_STATUS`, `SQ_THREAD_TRACE_STATUS2`, and trace counters.

The common conventions are stable across the chunk:

- `REGISTER__FIELD__SHIFT` gives the least-significant bit position.
- `REGISTER__FIELD_MASK` gives the full bit mask for the field.
- Counter result registers typically expose a single 32-bit field such as `PERFCOUNTER_LO`, `PERFCOUNTER_HI`, `DATA`, `COUNT`, or `CNTR`.
- Select registers commonly use packed event selectors and modes: `PERF_SEL`, `PERF_SEL1`, `PERF_SEL2`, `PERF_SEL3`, `SPM_MODE`, `CNTR_MODE`, `PERF_MODE`, `PERF_MODE1`, `PERF_MODE2`, and `PERF_MODE3`.

## Control Flow

There is no executable control flow in this chunk. Hardware control semantics are encoded as bit positions:

- Counter lifecycle registers expose start/load/clear/enable bits, for example `GL2C_LB_CTR_CTRL__START`, `LOAD`, `CLEAR`, and `PERF_CNTR_EN_OVERRIDE`.
- Perf monitor control is represented through `CP_PERFMON_CNTL` fields for perfmon state, SPM state, enable mode, and sample enable.
- Window and latency stats controls expose `INDEX`, `ALWAYS` or `CLEAR`, and `ENABLE` fields for CP/CPF/CPG/CPC counter windows.
- SQ/SQG perf control fields enable shader-stage counting (`PS_EN`, `GS_EN`, `HS_EN`, `CS_EN`) and disable individual ME/pipe perf paths.
- SQ thread trace control fields configure mode, VMID coverage, GL1 perf collection, interrupts, double buffering, watermarks, stalls, timers, wave-start behavior, sync markers/draws, auto-flush behavior, and draw-event capture.

Runtime sequencing is owned by code outside this header. Typical users must select counters, clear or start collection, sample/read low/high data registers, and interpret status bits using these masks.

## State and Hardware Meaning

This chunk describes mutable GPU register state rather than software state.

Important state categories visible here:

- Cache/coherency and memory behavior: GL2C and GL2A fields control metadata coherency, priority routing, hash behavior, uncached/read-bypass behavior, writeback optimization, GMI disabling, NACK behavior, safe mode, discard stalls, address matching, and response throttling.
- Performance counter data: many `*_PERFCOUNTER*_LO` and `*_HI` registers expose 32-bit halves of sampled counters. Some combined high registers, such as `GCEA_PERFCOUNTER_HI` and `GUS_PERFCOUNTER_HI`, also include compare-value fields.
- Performance counter selection: `*_SELECT` and `*_SELECT1` registers choose event IDs and counter modes for multiple hardware blocks. The repeated layout suggests pairs of selectors per register, with additional selectors in the `SELECT1` companion registers.
- GRBM busy-mask selection: GRBM select registers include per-block busy/clean user-defined mask bits for DB, CB, TA, SX, SPI, SC, PA, CP, GDS, BCI, RLC, TCP, GE, UTCL2, EA, RMI, and per-shader-engine variants such as UTCL1, GL1CC, GL1H, PC, and SEDC.
- TCP filtering: TCP filter registers can filter by buffer/flat/dimension/data format/numeric format/sw mode/sample count/opcode type/SLC/DLC/GLC/compression and enable each filter independently.
- SQ thread tracing: buffer base/size, write pointer, busy/status, token masks, and dropped/draw/marker counters describe trace-buffer ownership and capture progress.
- GCEA result control: `GCEA_PERFCOUNTER*_CFG`, `GCEA_PERFCOUNTER2_MODE`, and `GCEA_PERFCOUNTER_RSLT_CNTL` expose event ranges, compare modes/values, start/stop triggers, enable-any, clear-all, and stop-on-saturate controls.

## Dependencies

This header depends on preprocessor inclusion by AMDGPU driver code; the chunk itself has no `#include`s. Practical use depends on:

- The matching register-address header for GC 11.0.3, likely the companion `gc_11_0_3_d.h`, which defines register offsets.
- AMDGPU register access helpers and macros that combine shifts/masks with MMIO reads and writes.
- Hardware documentation or generated register database semantics for valid enum values in fields such as `PERF_SEL`, `SPM_MODE`, `CNTR_MODE`, `PERF_MODE`, thread trace modes, and cache-control tuning bits.
- Adjacent chunks of this same oversized header for complete register definitions cut by the chunk boundaries.

## Risks

- Boundary incompleteness: `GL2C_CTRL3` is partial at the start of this chunk. A reader using only this report would miss earlier fields such as metadata coherency, nofill, next-line prefetch, bank-linear hash mode, HTILE priority, and uncached atomic conversion shifts.
- Generated-header drift: masks and shifts must match silicon/register database definitions exactly. Manual edits would be high risk because a one-bit error changes hardware programming behavior.
- Reserved or undocumented bits are not named here. Callers must preserve unknown bits during read-modify-write unless the owning driver path intentionally writes full register values.
- Counter read consistency is external. Low/high counter halves may require specific ordering, latching, or perfmon state control that is not encoded by these macros.
- Repeated select-register layouts are easy to misuse: `PERF_SEL`, `PERF_SEL1`, `PERF_SEL2`, and `PERF_SEL3` occupy different bit ranges across base and `SELECT1` registers.
- Thread trace fields expose buffer addresses, sizes, interrupts, stalls, and write pointers; incorrect programming could cause missing traces, dropped data, or writes to unintended GPU memory.
- Some control bits alter cache priority, coherency, throttling, or disable paths. These are performance- and correctness-sensitive and should be changed only by code that has ASIC-specific validation.

## Unresolved Cross-Chunk References

- Lines before 32361 contain the opening part of `GL2C_CTRL3`; this chunk only includes fields from `IO_CHANNEL_ENABLE` onward plus the masks.
- The previous chunk likely contains `GL2C_CM_CTRL2` and the start of the GL2C control-register sequence, which is needed to describe the whole GL2C block coherently.
- The next chunk continues the GDS perf select sequence with `GDS_PERFCOUNTER1_SELECT1`, `GDS_PERFCOUNTER2_SELECT1`, `GDS_PERFCOUNTER3_SELECT1`, and then subsequent select registers such as TA. The GDS selector family is therefore incomplete in this chunk.
- Register addresses are not present in this `_sh_mask.h` file; the merged file report should connect these field macros to the corresponding address definitions from companion generated headers.
- Valid event selector values for performance counters are not present in this chunk. They may live in hardware docs, PM4/perfmon code, or other AMDGPU perf counter tables.
