# Research: sources/gcc/gcc/config/i386/x86-tune-sched-atom.cc

## Purpose
This file implements x86 scheduler ready-list reordering hooks for Atom-family cores, specifically Bonnell and Silvermont-class logic plus a generic Intel path for one tie-breaker. Its goal is to improve issue ordering after reload by recognizing two hardware-sensitive cases: pipelined integer multiply on Bonnell and better top-of-ready-list selection on Silvermont when nominal priorities are equal.

## Important APIs/data structures
- `do_reorder_for_imul(rtx_insn **ready, int n_ready)` searches the ready list for an instruction that produces inputs to a top-of-list `SImode` `MULT`, then promotes that producer if the dependency shape is favorable.
- `swap_top_of_ready_list(rtx_insn **ready, int n_ready)` compares the top two ready instructions when priorities tie and uses dependency tick history plus load preference to decide whether to swap them.
- `ix86_atom_sched_reorder(FILE *dump, int sched_verbose, rtx_insn **ready, int *pn_ready, int clock_var)` is the exported hook that the scheduler calls. It returns the issue rate and mutates the ready list in place.
- Core GCC scheduler data and helpers used here include `rtx_insn`, `dep_t`, `sd_iterator_def`, `FOR_EACH_DEP`, `single_set`, `PATTERN`, `INSN_UID`, `INSN_PRIORITY`, `HID(insn)->tick`, and `sel_sched_p()`.
- CPU gating relies on `TARGET_CPU_P(BONNELL)`, `TARGET_CPU_P(SILVERMONT)`, and `TARGET_CPU_P(INTEL)`.

## Control flow
- `ix86_atom_sched_reorder` starts by computing `issue_rate = ix86_issue_rate()`.
- It exits early unless the target CPU is Bonnell, Silvermont, or Intel, the ready list has more than one instruction, and reload has completed.
- It first calls `do_reorder_for_imul`:
  - Requires the current top ready instruction to be a single-set `SImode MULT`.
  - Scans lower ready entries backward.
  - Skips non-debug filtering failures and skips other `SImode MULT` candidates.
  - Walks forward dependencies of each candidate looking for a dependee that is an `SImode MULT`.
  - Verifies the multiply has no competing producer other than the candidate before selecting it.
  - If found, it rotates that producer to the top of the ready list.
- If the multiply-specific path does not trigger, the hook optionally calls `swap_top_of_ready_list`:
  - Disabled for selective scheduling because `HID(...)->tick` is unavailable there.
  - Requires both top instructions to be non-debug, non-jump, single-set instructions with known and equal priorities.
  - Compares the latest resource-back dependency tick for each instruction.
  - If ticks tie, prefers a load over a non-load.
  - If the second instruction looks better, the hook swaps the top two entries.

## Dependencies
- Depends on GCC RTL and scheduler internals from `rtl.h`, `recog.h`, `insn-attr.h`, `sched-int.h`, and related target headers.
- Relies on instruction attribute queries such as `get_attr_memory`.
- Uses scheduler dependency graph traversal in both forward and resource-backward directions.
- Requires post-reload scheduling context through `reload_completed`.

## Integration points
- This file plugs directly into the x86 backend’s scheduler hook chain through `ix86_atom_sched_reorder`.
- Its mutations affect Haifa scheduling decisions by changing which ready instruction issues next.
- Debug output integrates with scheduler tracing via the `dump` stream and `sched_verbose` level.
- The tie-breaker depends on hidden scheduler bookkeeping (`HID(insn)->tick`), so it is coupled to scheduler implementation details rather than just RTL shape.

## Risks
- The multiply heuristic is intentionally narrow: it only recognizes single-set `SImode MULT` patterns, so equivalent multiply forms wrapped differently in RTL will be ignored.
- `swap_top_of_ready_list` assumes `HID(insn)->tick` is populated, which is why selective scheduling is excluded. Using the hook in the wrong scheduling mode would misbehave.
- The heuristics are in-place list mutations with little structural validation beyond opcode checks, so backend changes to dependency semantics or attribute generation could silently reduce their effectiveness.
- Intel gating in the Silvermont-style swap logic is broad; if future Intel subtargets have materially different decoder/resource behavior, the heuristic may become overgeneral.

## Test/build signals
- Build signal: this file should fail quickly if scheduler internals like `dep_t`, `HID`, or dependency list kinds change.
- Behavioral signal: scheduler dump output should show `atom sched_reorder` or `slm sched_reorder` messages when the heuristics trigger.
- Regression signal: post-reload instruction-order tests or microarchitecture-specific performance benchmarks for multiply-heavy loops and equal-priority ready-list cases are the best evidence that the hook still helps.
- Absence signal: if ready-list transformations stop appearing in dumps for Bonnell/Silvermont workloads, it likely means upstream RTL or dependency shapes drifted away from the assumptions in this file.
