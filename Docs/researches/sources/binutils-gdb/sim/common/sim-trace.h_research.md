# Research: sources/binutils-gdb/sim/common/sim-trace.h

Source group: `group-000602-397a5e69c891`
Grouped report: `Docs/researches/groups/group-000602-397a5e69c891_research.md`

## `sources/binutils-gdb/sim/common/sim-trace.h`
- Purpose: declares the trace ABI used by simulators and exposes macro front-ends for state-level tracing, CPU-level tracing, ALU/FPU/branch helpers, and debug output.
- Important symbols: trace category enum (`TRACE_INSN_IDX` through `TRACE_DEBUG_IDX`) defines stable bit positions; `TRACE_USEFUL_MASK` controls what `-t` means; `WITH_TRACE_*` and `TRACE_*_P` macros gate compiled-in vs enabled-at-runtime tracing.
- Data model: `TRACE_DATA` stores summary flag state, per-category flag bytes, trace output file, formatted prefix buffer, a small typed input/result scratch buffer, optional address-range filter, and cached disassembler state (`dis_bfd`, `disassembler`, `dis_info`).
- Dependencies: requires BFD/disassembler headers and simulator-wide types/macros (`SIM_DESC`, `sim_cpu`, `ADDR_RANGE`, `unsigned_word`, `fp_word`, `_sim_fpu`).
- Integration role: most simulators should consume this header rather than calling low-level formatting directly; macros such as `TRACE_ALU_INPUT*`, `TRACE_FP_RESULT*`, `TRACE_BRANCH_RESULT`, and `TRACE_DISASM` are the expected instrumentation surface.
- Risks: `MAX_TRACE_VALUES` defaults to 32 and `trace_flags` is byte-per-flag, so category growth is bounded and bitmask math assumes the enum stays within that space; `TRACE_INPUT_*` arrays are fixed at 16 slots, matching the implementation’s fragile buffering limit.
- Study notes: there are parallel “system” (`STRACE_*`) and “CPU” (`TRACE_*`) namespaces sharing the same bit indices; `DEBUG_P` and `sim_debug_printf` are colocated here rather than a separate debug header.
