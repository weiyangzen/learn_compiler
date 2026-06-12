# Chunk Research: chunk_d052ecad6a72_0013

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_sh_mask.h`  
Line range: 30106-32570

## Scope

This chunk is a generated AMD GC 10.3.0 ASIC register field header slice. It exports C preprocessor constants only: `__SHIFT` bit offsets and `_MASK` bit masks for MMIO register fields. There are no functions, structs, loops, branches, locks, allocations, or direct register reads/writes in this range.

The range starts inside `SQ_PERFCOUNTER_CTRL`, immediately after several shader-stage enable shifts were defined in the previous chunk, and ends inside `RLC_PG_CNTL` before all of that register's masks are visible. Most of the visible surface is performance counter selection/control for graphics blocks, followed by RLC streaming performance monitor, VM/SDMA performance counters, RTAVFS controls, and the start of core RLC control/power-management definitions.

## Exported APIs and Macro Families

- `SQ_PERFCOUNTER_CTRL` tail macros expose shader-stage perf counter enables (`PS`, `VS`, `GS`, `ES`, `HS`, `LS`, `CS`), counter rate, flush disable, and per-ME/per-pipe performance disable bits. `SQ_PERFCOUNTER_CTRL2` adds a `FORCE_EN` bit.
- `GCEA_PERFCOUNTER*` and `GUS_PERFCOUNTER*` macros define GC global/event accumulator style counter selection, compare mode/value fields, range-style config registers with `ENABLE`/`CLEAR`, and result-control registers with start/stop trigger, `ENABLE_ANY`, `CLEAR_ALL`, and stop-on-saturate bits.
- Graphics pipeline perfcounter selector families cover `SX`, `GDS`, `TA`, `TD`, `TCP`, `GL2C`, `GL2A`, `GL1C`, `CHC`, `CHCG`, `CB`, `DB`, `RMI`, `GCR`, `UTCL1`, `PA_PH`, `GL1A`, and `CHA`. The common pattern is `PERF_SEL`, optional `PERF_SEL1/2/3`, `CNTR_MODE` or `COUNTER_MODE`, and `PERF_MODE*` fields. Some registers only expose a single selector.
- `CB_PERFCOUNTER_FILTER` adds color-block perf filtering fields for sample mask, color mask, stencil reference/mask, shader mask, surface/slab fields, and depth/stencil target selection.
- `RLC_SPM_*` macros define the RLC streaming performance monitor programming surface: ring base/size/read/write pointers, segment sizes and thresholds, SE/global mux-select indirect address/data registers, sample and mux skew controls, sample-delay indirect registers, accumulator data/control RAM address/data, accumulator status/control/mode/threshold/sample count/write count, SWA variants, virtual pause/status, and gfx clock high/low count fields.
- `RLC_PERFMON_*`, `RLC_PERFCOUNTER*`, and `RLC_GPU_IOV_PERF_CNT_*` expose RLC performance monitor state, two RLC counter selects, IOV perf counter enable/mode/reset, VFID/CNT_ID addressed read/write data windows, and perfmon clock state.
- `GCMC_VM_L2_PERFCOUNTER*_CFG`, `GCUTCL2_PERFCOUNTER*_CFG`, and their `*_RSLT_CNTL` registers describe VM L2 and GC UTCL2 performance counter config/result control blocks. They use repeated `PERF_SEL`, `PERF_SEL_END`, `PERF_MODE`, `ENABLE`, and `CLEAR` fields plus start/stop/clear/result control fields.
- `GCVML2_PERFCOUNTER2_*` macros define VM L2 performance counter select/select1/mode registers with four selectable events and four compare modes/values.
- `SDMA0` through `SDMA3` perf counter macros define per-engine `PERFCNT_PERFCOUNTER{0,1}_CFG`, result-control, misc control, and select/select1 registers. They repeat across the four SDMA instances.
- `GRTAVFS_*` and `RTAVFS_*` macros expose RTAVFS register address/data accessors, read/write control/status, target frequency request, target voltage valid state, soft reset, PSM sample control, and clock mux/force fields.
- `RLC_*` core macros starting at `gc_rlcdec` expose RLC enable/step/cache controls, F32 ucode thread versions, busy status, memory sleep delays, SMU/RLCV safe-mode command/message/response fields, GPM timer programming/status/interrupts, legacy interrupt status/clear, load-balancer counters/control, MGCG control, jump table restore, PG delay, clock count capture, ucode flags, GPM thread reset, CP DMA completion flags, clock count control/status, RLCG doorbell control/status/data, CGTT/MGCG override, GPU clock 32-bit selector/data, and the beginning of `RLC_PG_CNTL`.

## Control Flow and Programming Model

This header has no executable control flow. The field names describe hardware programming flows that driver code implements elsewhere:

- Perf counter programming generally follows a select/config/control/readback model: choose `PERF_SEL` fields, select counter modes, enable or clear counters, optionally define start/stop triggers, then read result registers outside this chunk's direct scope.
- Many selector families pack multiple events into one 32-bit register: primary/secondary selections usually start at bits `0x0` and `0xa`, counter mode at `0x14`, and perf modes in the upper nibbles. `*_SELECT1` registers commonly carry selectors 2 and 3 plus their modes.
- RLC SPM programming appears stateful and staged: configure ring base/size and segment sizes, program global/SE mux selectors through address/data pairs, tune skew/sample delay, set accumulator RAM addresses/data, arm or strobe accumulation/SPM/SWA controls, then poll `RLC_SPM_ACCUM_STATUS` and read counters.
- RLC GPU IOV perf counter access is indirect: `RLC_GPU_IOV_PERF_CNT_*_ADDR` selects `VFID` and `CNT_ID`, then read/write data registers carry the 32-bit counter data. The `CNTL` register gates enable, mode selection, and reset.
- RTAVFS access is also indirect: address and write-data registers feed `GRTAVFS_RTAVFS_REG_CTRL` write/read enables, and `GRTAVFS_RTAVFS_REG_STATUS` reports write acknowledgement or read-data validity.
- RLC core control/status fields imply sequences around enabling F32 RLC execution, stepping, checking busy bits, coordinating safe-mode command/response with SMU or RLCV, programming GPM timers and interrupts, and managing clock/power-gating controls.

## State Represented

The macros represent hardware state layouts, not software-owned state.

- Perfcounter state includes event selectors, selector modes, compare modes/values, counter ranges, enable/clear bits, trigger configuration, soft reset bits, clock gating state, and filter criteria.
- RLC SPM state includes ring buffer base/size/pointers, segment sizing for global and shader-engine streams, mux-select RAM addressing/data, sample delay/skew parameters, accumulator controller/data RAM windows, completion/overflow/armed/in-progress flags, automatic accumulation/SPM/SWA enable flags, and virtual sampling pause status.
- VM, UTCL, RMI, GCR, UTCL1, PA, cache, color/depth, and SDMA perf state is exposed through repeated selector/config/result-control fields. The chunk does not include event enum tables, so field values are opaque hardware IDs.
- RTAVFS state includes target frequency and voltage request/valid bits, sampled PSM count, reset override, and clock source/force state.
- RLC state includes enable/cache/step controls, ucode thread version fields, busy status for RLC subblocks and threads, memory light/deep sleep controls, safe-mode command/response payloads, timestamp counters, GPM timers and interrupt status/clear bits, load-balancer counters, memory clock-gating controls, GPU clock sampling/capture controls, doorbell configuration/data/status, CGTT/MGCG override bits, and the first visible power-gating controls.

## Dependencies and Consumers

This slice depends only on C preprocessor inclusion and the AMD generated ASIC register naming convention. It is intended to be paired with the matching GC 10.3.0 register offset/base-index header so that these masks and shifts can be applied to concrete MMIO addresses.

Consumers are AMDGPU kernel driver code paths that compose register values, update bitfields, poll status, or decode readback using macros such as `REG_SET_FIELD`, `REG_GET_FIELD`, or equivalent generated register helpers. Semantic dependencies not present here include hardware event ID enumerations, legal values for multi-bit modes, register access ordering, clock/power domain prerequisites, write-one-to-clear behavior, reset defaults, and synchronization requirements around RLC/SMU/RLCV interactions.

## Risks

- The chunk begins mid-register. `SQ_PERFCOUNTER_CTRL__PS_EN__SHIFT` through `HS_EN__SHIFT` and the register comment are outside this line range, so this report cannot stand alone as a complete `SQ_PERFCOUNTER_CTRL` definition.
- The chunk ends mid-register. `RLC_PG_CNTL` masks after `CP_PG_DISABLE_MASK`, including visible shift fields for CHUB/SMU handshakes, ultra-low-voltage enable, and reserved ranges, continue in the next chunk.
- Repeated perf counter families are easy to misuse because similarly named registers differ subtly in field width. For example, some blocks use 10-bit `PERF_SEL` masks while RMI/GCR use 9-bit selector masks and some counters omit secondary selector or mode fields.
- Reserved masks are explicitly defined for many RLC/SPM/RTAVFS registers. Driver writes must preserve or intentionally program only documented fields; broad writes risk touching reserved bits.
- Status, clear, ack, reset, strobe, and enable bits sit near each other in several blocks. The header does not encode whether a bit is write-one-to-clear, self-clearing, level-sensitive, or requires polling, so consumers must rely on hardware documentation and surrounding driver sequences.
- Incorrect shift/mask values in this generated header can corrupt adjacent MMIO fields, with possible effects including bad performance data, failed SPM capture, SDMA/VM counter misconfiguration, RLC hangs, invalid power-gating state, or broken SMU/RLC handshakes.

## Unresolved Cross-Chunk References

- Lines before 30106 contain the start of `SQ_PERFCOUNTER_CTRL` and preceding `SQ_PERFCOUNTER*_SELECT` definitions, which are needed to understand the complete SQ perf counter block.
- Later lines continue `RLC_PG_CNTL` with the remaining masks and then likely continue the `gc_rlcdec` register block with thread priority/enable, doorbell range, CGCG/CGLS controls, and other RLC power-management fields.
- Companion address headers for GC 10.3.0 are required to map every macro family here to its MMIO offset and instance/base index.
- Driver source outside this header is required to resolve valid event IDs, enum meanings for perf modes/counter modes, SPM ring programming order, safe-mode message values, RTAVFS indirect access protocol, timer interrupt semantics, and RLC power-gating sequencing.
