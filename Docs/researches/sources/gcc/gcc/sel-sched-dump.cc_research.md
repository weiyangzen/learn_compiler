# Research: sources/gcc/gcc/sel-sched-dump.cc

## Purpose
This file implements the selective scheduler's dump and debug infrastructure. It formats scheduler IR objects such as insns, virtual insns, expressions, availability sets, liveness sets, fences, and CFGs for either the normal scheduler log stream or Graphviz `.dot` output, and it provides debugger-friendly helper entry points for inspecting live scheduler state.

## Important APIs/Data Structures
- High-level dump configuration is controlled by `sel_dump_cfg_flags`, `sel_debug_cfg_flags`, `sel_dump_cfg_p`, `sel_dump_cfg_fileno`, and `sel_debug_cfg_fileno`.
- Output routing is managed by `sched_dump_to_dot_p` plus the private `saved_sched_dump` stack slot used by `switch_dump()` and `restore_dump()`.
- Default formatting policies are captured in `dump_insn_rtx_flags`, `dump_vinsn_flags`, `dump_expr_flags`, `debug_insn_rtx_flags`, `debug_vinsn_flags`, `debug_expr_flags`, `debug_insn_flags`, and `dump_flist_insn_flags`.
- Core public dump APIs are `dump_insn_rtx_1`, `dump_vinsn_1`, `dump_expr_1`, `dump_insn_1`, `dump_av_set`, `dump_lv_set`, `dump_blist`, `dump_flist`, `dump_insn_vector`, `dump_hard_reg_set`, `sel_print`, `sel_print_insn`, `sel_debug_cfg_1`, `sel_debug_cfg`, and `setup_dump_cfg_params`.
- CFG dumping relies on private helpers `sel_dump_cfg_insn`, `sel_dump_cfg_edge`, `has_preds_in_current_region_p`, `sel_dump_cfg_2`, and `sel_dump_cfg_1`.

## Control Flow
The basic dump path is layered:
- a public `dump_*` or `debug_*` function chooses defaults;
- `debug_*` functions temporarily redirect `sched_dump` to `stderr` using `switch_dump()`/`restore_dump()`;
- object-specific formatters print fields according to flag bits;
- all textual emission goes through `sel_print()`, which either writes directly to `sched_dump` or escapes special characters when producing dot labels.

Formatting routines are specialized by object type:
- `dump_insn_rtx_1()` prints raw RTL instruction identity, pattern text, and block number.
- `dump_vinsn_1()` prints the wrapped insn, vinsn type, count, and optional cost.
- `dump_expr_1()` prints expression-level speculative state, usefulness, priority, scheduling count, done-state bits, origin block, and target availability.
- `dump_insn_1()` prints either the attached expression or just pattern/UID-oriented data, then optional seqno and scheduled cycle.
- `dump_av_set()` and `dump_lv_set()` iterate set containers and emit compact textual forms tuned for either log or dot output.

CFG dumping starts in `sel_debug_cfg()` or `sel_debug_cfg_1(flags)`, which temporarily force cfg dumping on and call `sel_dump_cfg_1("sel-debug-cfg", flags)`. That function constructs a numbered `.dot` filename and opens the file. `sel_dump_cfg_2()` then:
- switches the output mode to dot;
- walks every basic block in the current function;
- decides whether the block is fully in scope, partially in scope, or omitted based on current-region flags;
- assembles record labels containing block metadata, optional note lists, availability sets, liveness sets, and insn listings;
- emits colored/weighted CFG edges with `sel_dump_cfg_edge()`;
- restores the previous dump stream and log mode.

## Dependencies
- The file depends on RTL, dataflow, insn attributes, and `cselib` infrastructure through its include list.
- Under `INSN_SCHEDULING`, it depends directly on scheduler internals from `sched-int.h`, CFG loop metadata, selective scheduler IR types from `sel-sched-ir.h`, and its own public declarations from `sel-sched-dump.h`.
- Pretty-printing depends on `str_pattern_slim`, `print_rtl_single`, `current_function_name()`, register-name tables, and current-region predicates/macros supplied by the scheduler.
- `debug_mem_addr_value()` depends on cselib canonicalization and address extraction routines to show the current value-based address of a memory reference.

## Integration Points
- This is the primary human-facing diagnostics layer for selective scheduling internals. Other scheduler code can call the public `dump_*`, `debug_*`, and CFG dump functions without duplicating formatting logic.
- It integrates with global scheduler state through `sched_dump`, `sched_luids`, `INSN_LUID`, `INSN_SCHED_TIMES`, `INSN_SEQNO`, `INSN_SCHED_CYCLE`, `BB_*` accessors, `fences`, and current-region membership checks.
- The file bridges normal logs and dot graphs through the shared `sel_print()` API and the `sched_dump_to_dot_p` mode bit, so callers do not need separate formatting paths.
- `sel_print_insn()` is a hook-style formatter intended to be called by external pretty printers or dump subsystems that want a concise per-insn status string.

## Risks
- The output system is global and non-nestable by design: `switch_dump()` asserts that no prior redirection is active. Any future caller that tries nested redirection will fail immediately.
- `sel_print()` dynamically allocates and rewrites strings when emitting dot labels. Incorrect assumptions about escaping or buffer growth would corrupt graph output.
- Much of the formatting logic depends on scheduler invariants being current, such as valid LUIDs, expression attachments, availability/liveness validity bits, and fence metadata. Dumping stale state could mislead debugging even when the dump code itself is correct.
- The `.dot` dumping path walks all function blocks but conditionally shows partial context for blocks adjacent to the current region. That mixed-scope output is useful, but it can be misread if callers assume every shown block is fully scheduled state.

## Test/Build Signals
- The dump implementation is mostly inside `#ifdef INSN_SCHEDULING`, making scheduler-enabled builds the only ones that exercise it.
- The file is rich in debugger-only entry points (`DEBUG_FUNCTION` overloads for insns, vinsns, expressions, sets, and memory addresses), which is a strong signal that the intended verification workflow is interactive or dump-based.
- `setup_dump_cfg_params()` establishes deterministic defaults for CFG dump settings, and the numbered file naming in `sel_dump_cfg_1()` shows that repeated compiler runs can emit ordered debug artifacts for inspection.
- Assertions such as the one in `switch_dump()` and guarded formatting branches around validity bits provide lightweight runtime consistency checks during debug or test builds.
