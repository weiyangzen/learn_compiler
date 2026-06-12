# Research: sources/gcc/gcc/sel-sched-dump.h

## Purpose
This header defines the public dump/debug interface for GCC's selective scheduler logging infrastructure. It publishes the flag enums that control what gets printed, exposes the dump and debug entry points implemented in `sel-sched-dump.cc`, and provides a compact contract for CFG visualization and scheduler-IR inspection.

## Important APIs/Data Structures
- `enum sel_dump_cfg_def` defines bit flags for CFG-dot dumping, including current-region restriction, note-list dumping, availability/liveness set dumping, insn dumping, fence visualization, seqno display, function-name display, loop-number display, and the combined `SEL_DUMP_CFG_FLAGS` default.
- `enum dump_insn_rtx_def` controls raw RTL insn printing: UID, pattern, block number, or all fields.
- `enum dump_vinsn_def` controls virtual-insn dumping: backing insn RTL, type, count, cost, or all fields.
- `enum dump_expr_def` controls expression dumping: vinsn, speculation marker, priority, schedule count, done-state, origin block, usefulness, or all fields.
- `enum dump_insn_def` controls stream-insn dumping: attached expression, seqno, scheduled cycle, UID, pattern, block number, or all fields.
- Public APIs include the `dump_*` and `debug_*` families for insns, vinsns, expressions, vectors, availability sets, liveness sets, instruction/boundary/fence lists, hard-register sets, and CFG snapshots.
- `sched_dump_to_dot_p` is the visible mode bit that lets other code know whether formatting is targeting dot output instead of the regular log stream.

## Control Flow
As a header, it contains no runtime algorithm, but it defines the shape of the dump pipeline:
- callers choose a data type and a flag set from the published enums;
- they invoke one of the `dump_*` or `debug_*` entry points;
- for CFG dumping, they can either call `sel_debug_cfg()` with defaults or `sel_debug_cfg_1(flags)`/`setup_dump_cfg_params()` to control dot output behavior.

The header also hints at the layering inside the implementation:
- low-level formatted emission goes through `sel_print()` and `sel_print_insn()`;
- object dumping is split by IR abstraction level (`rtx`, `vinsn_t`, `expr_t`, stream `insn_t`);
- CFG dumping is distinct from textual object dumps and uses dedicated setup/debug entry points.

## Dependencies
- The declarations depend on scheduler-visible GCC types such as `rtx`, `rtx_insn`, `vinsn_t`, `expr_t`, `insn_t`, `av_set_t`, `regset`, `bitmap`, `blist_t`, `flist_t`, `ilist_t`, `rtx_vec_t`, and `HARD_REG_SET`.
- The header assumes the selective scheduler IR types are already available from upstream includes before this file is consumed.
- It is tightly coupled to the implementation file `sel-sched-dump.cc`, which is named explicitly in the comment introducing the function declarations.

## Integration Points
- This is the interface that other selective-scheduling code uses to dump state without knowing implementation details.
- The flag enums are shared vocabulary across callers, letting different subsystems request consistent levels of verbosity.
- CFG visualization hooks (`sel_debug_cfg_1`, `sel_debug_cfg`, `setup_dump_cfg_params`) integrate the dump layer with scheduler-region debugging workflows.
- The existence of `sel_print_insn()` and `sched_dump_to_dot_p` shows that this header also supports callers that need to adapt formatting behavior rather than only invoke complete dumps.

## Risks
- The API surface is broad and overloaded, especially the many `debug(...)` overloads. That is convenient for debugger use but increases the chance of ambiguous or surprising call resolution if surrounding types evolve.
- The flag enums are bitmask contracts shared between callers and implementation. Adding or reinterpreting bits must preserve existing combinations like `*_ALL` and `SEL_DUMP_CFG_FLAGS`.
- Several declarations such as `free_sel_dump_data`, `block_start`, `block_finish`, `get_print_blocks_num`, `line_start`, and `line_finish` imply additional implementation state management; if those internals drift without matching API expectations, dump formatting can become inconsistent.

## Test/Build Signals
- The declarations are intended for scheduler-enabled builds and mirror the `INSN_SCHEDULING`-guarded implementation file.
- The header exposes many debug-only style entry points rather than pure production APIs, which indicates that compiler debugging and dump inspection are first-class consumers.
- The explicit default bitsets (`SEL_DUMP_CFG_FLAGS`, `DUMP_*_ALL`) provide stable baseline configurations that are useful for regression dumps and reproducible diagnostics.
