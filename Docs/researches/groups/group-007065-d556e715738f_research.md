## `sources/llvm-project/llvm/test/tools/llvm-mca/ARM/m85-mve-int.s`
- Purpose: an auto-generated `llvm-mca` instruction-table regression for Cortex-M85 MVE integer/vector instructions. The `RUN` line fixes `thumbv8.1-m.main-none-none-eabi`, `-mcpu=cortex-m85`, `-mattr=+mve.fp`, and checks printed scheduling/resource data with `FileCheck`.
- Important visible coverage: a very broad sweep of MVE integer op families (`vab*`, `vadd*`, `vmax/min*`, `vmla/mls*`, `vmov*`, `vmul*`, saturating shifts/arithmetic, reductions, reverses, predicate-independent logical ops). Checks validate per-instruction uOps/latency/throughput, side-effect flags, resource names, total per-iteration pressure, and per-instruction pressure.
- Integration/risk/study notes: this file is tightly coupled to the M85 scheduling model and asm-printer canonicalization, so it is brittle to scheduler renames or alias changes. Visible patterns are useful: many simple vector ALU ops are `1` uOp with latency `1` or `2`; reductions/accumulations often have latency `4`; carry/borrow and `vshlc` are marked with unmodeled side effects; pressure is concentrated on `M85UnitSlot0`, VFP sub-units, and `M85UnitVPortH/L`, not memory units.

## `sources/llvm-project/llvm/test/tools/llvm-mca/ARM/m85-mve-pred.s`
- Purpose: Cortex-M85 MVE predicate-path regression covering compare, tail-predicate, predicate setup, predicated execution, and predicate load/store instructions under `llvm-mca -instruction-tables`.
- Important visible coverage: `vcmp`/`vpt` variants across FP and integer element types, vector-vs-vector and vector-vs-scalar forms, `vctp.{8,16,32,64}`, `vpst`, `vorrt`, plus `vstr p0` and `vldr p0`. The source also records a known gap: `#vpnot FIXME: crashes compiler`.
- Integration/risk/study notes: the file ensures predicate-producing instructions are modeled and emitted correctly, including side-effect marking for `vpst`/`vpt*` and predicate memory ops. It is sensitive to canonicalization (`vorrt q0, q0, q0` is checked as `vmovt q0, q0`), to crash fixes around `vpnot`, and to predicate memory scheduling. Study-wise, most compares/tail-predicate ops are `1` uOp, latency `1`, throughput `2.00`; predicate load/store are the only visible memory users.

## `sources/llvm-project/llvm/test/tools/llvm-mca/ARM/memcpy-ldm-stm.s`
- Purpose: a small Swift/ARM throughput-and-timeline test modeling a memcpy-like `ldm`/`stm` pair over 300 iterations.
- Important visible checks: `ldm r2!, {r3, r4, r5, r6, r12, lr}` is modeled as `3` uOps, latency `18`, throughput `2.00`, load; `stm r0!, ...` is `5` uOps, latency `1`, throughput `2.00`, store. The file also checks totals, block throughput `4.0`, resource pressure on Swift ports, timeline rows, and average wait times.
- Integration/risk/study notes: this is a targeted regression for Swift’s multi-register memory scheduling and timeline formatting. The most useful study point is the queueing behavior: `stm` waits much longer in the scheduler than `ldm`, showing copy throughput is dominated by the long-latency load/update side and resource contention rather than store execution latency alone.

## `sources/llvm-project/llvm/test/tools/llvm-mca/ARM/simple-cortex-m33.s`
- Purpose: minimal Cortex-M33 smoke test for `llvm-mca` instruction-table output on two Thumb scalar instructions.
- Important visible checks: `sub sp, #4` and `add r2, sp, #4` are both `1` uOp, latency `1`, throughput `1.00`; only one resource, `M4Unit`, is printed, with pressure `1.00` per instruction.
- Integration/risk/study notes: this mostly guards basic target selection, formatting, and a trivial scheduler model path. Coverage is intentionally tiny, so it will catch gross regressions but not subtle M33 scheduling issues.

## `sources/llvm-project/llvm/test/tools/llvm-mca/ARM/simple-test-cortex-a9.s`
- Purpose: minimal Cortex-A9 summary/instruction-table regression using a single VFP add repeated 100 times.
- Important visible checks: `vadd.f32 s0, s2, s2` is `1` uOp, latency `4`, throughput `1.00`; total cycles are `105`, IPC `0.95`, block throughput `1.0`. Resource pressure is assigned to `A9UnitAGU` and `A9UnitFP`.
- Integration/risk/study notes: this is a small end-to-end sanity check for A9 modeling and summary math. It is brittle to scheduler tweaks because totals and resource assignment are asserted exactly.

## `sources/llvm-project/llvm/test/tools/llvm-mca/ARM/unsupported-write-variant.s`
- Purpose: negative test expecting `llvm-mca` to fail on an ARM Swift instruction whose write variant cannot be resolved.
- Important visible checks: `RUN` uses `not llvm-mca ... 2>&1`, the instruction is `add r3, r1, r12, lsl #2`, and `FileCheck` expects `error: unable to resolve scheduling class for write variant.` with the offending instruction echoed back.
- Integration/risk/study notes: `XFAIL: *` and the `D54648` comment show this is intentionally parked in a transitional state. The main risk is maintenance drift: once the underlying bug is fixed, the test should stop being globally expected-fail and likely be rewritten.

## `sources/llvm-project/llvm/test/tools/llvm-mca/ARM/vld1-index-update.s`
- Purpose: Swift/ARM dependency-timing regression for NEON post-indexed loads, specifically the register writeback on `vld1.32`.
- Important visible checks: source comment states `r1` is updated in one cycle by `vld1.32`, allowing the next `add.w r1, r1, r12` to start one cycle later. `add` is `1` uOp/latency `1`/throughput `0.50`; `vld1.32 {d16, d17}, [r1]!` is `2` uOps/latency `4`/throughput `1.00` and loads.
- Integration/risk/study notes: this is a precise timing test for writeback semantics plus timeline rendering, so it is sensitive to any scheduler change around address-update readiness. The timeline and average-wait checks make it useful for studying recurrence behavior across iterations, not just isolated instruction costs.

## `sources/llvm-project/llvm/test/tools/llvm-mca/JSON/X86/instruction-tables-multiple-anonymous-regions.s`
- Purpose: JSON-schema regression for multiple unnamed `LLVM-MCA-BEGIN/END` regions on Haswell, using `-instruction-tables` and both stdout and `-o` file modes.
- Important visible checks: three anonymous regions are emitted in `CodeRegions`, each with empty `"Name": ""`, per-instruction latency/uOp/throughput data for `addl`, and `SimulationParameters`/`TargetInfo`. The `RUN` pipeline normalizes JSON with Python before `FileCheck`.
- Integration/risk/study notes: this test is about region splitting and JSON stability. A notable visible schema detail is that `ResourcePressureInfo` includes a synthetic aggregate row indexed after the last real instruction; consumers/tests must not assume every `InstructionIndex` maps directly to an element of `"Instructions"`.

## `sources/llvm-project/llvm/test/tools/llvm-mca/JSON/X86/instruction-tables-multiple-regions.s`
- Purpose: JSON regression for nested named MCA regions, verifying both outer and inner region emission.
- Important visible checks: `foo` spans four `addl` instructions, `bar` spans the middle two; JSON emits two `CodeRegions` with `"Name": "foo"` and `"Name": "bar"`. All visible instructions share Haswell add metrics: latency `1`, `1` uOp, throughput `0.25`.
- Integration/risk/study notes: this exercises region-stack handling, not just scheduling. The outer region includes the full enclosed instruction stream while the inner region is emitted separately, so parser changes around nesting would break this quickly; like the anonymous-region test, `ResourcePressureInfo` also carries a synthetic total row.

## `sources/llvm-project/llvm/test/tools/llvm-mca/JSON/X86/lit.local.cfg`
- Purpose: lit gating for the JSON/X86 test directory.
- Important visible logic: if `"X86"` is not present in `config.root.targets`, it sets `config.unsupported = True`.
- Integration/risk/study notes: this keeps the directory from running on builds without the X86 backend. It is intentionally minimal; any change in target naming conventions would affect the gate.

## `sources/llvm-project/llvm/test/tools/llvm-mca/JSON/X86/views-bottleneck.s`
- Purpose: JSON bottleneck-analysis regression on Haswell with some views explicitly disabled.
- Important visible checks: `RUN` enables `--bottleneck-analysis` and disables resource-pressure/instruction-info views. The JSON must still include `BottleneckAnalysis`, `Instructions`, `SummaryView`, `SimulationParameters`, and `TargetInfo`. The checked bottleneck is pure resource pressure on `HWPort5`, with `PressureIncreaseCycles` and `ResourcePressureCycles` both `56`.
- Integration/risk/study notes: this validates view-selection behavior and the bottleneck JSON payload, including opaque numeric dependency-edge fields like `Type` and `ResourceOrRegID`. It is brittle to analyzer internals because cycle counts and edge encoding are backend-specific.

## `sources/llvm-project/llvm/test/tools/llvm-mca/JSON/X86/views-custom-parameters.s`
- Purpose: broad JSON regression for “all views” output plus custom queue parameters on Haswell.
- Important visible checks: `RUN` passes `-lqueue=12 -squeue=12`, `--timeline`, `--all-stats`, and `--all-views`; JSON must include `BottleneckAnalysis`, `DispatchStatistics`, `InstructionInfoView`, `ResourcePressureView`, `SummaryView`, `TimelineView`, and `SimulationParameters` carrying the queue values.
- Integration/risk/study notes: this is effectively a schema-and-plumbing test for many JSON views at once, plus `-o` file output parity. Like the other JSON instruction-table tests, `ResourcePressureView` includes an aggregate row after the four real instructions; the timeline fields (`CycleDispatched`, `CycleIssued`, `CycleExecuted`, `CycleRetired`) are also checked exactly, so scheduler or formatting changes will surface here quickly.
