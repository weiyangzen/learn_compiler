# Research: sources/gcc/gcc/ifcvt.cc

## Purpose
`ifcvt.cc` implements RTL if-conversion in GCC. Its job is to recognize small CFG diamonds or near-diamonds around conditional branches and replace them with cheaper straight-line RTL when profitable. It supports three broad strategies in this file: target conditional execution, branchless non-conditional-execution rewrites (`noce_*`), and a few special CFG simplifications such as conditional traps and speculative hoisting from one side of a branch.

## Important APIs/Data Structures
- `ce_if_block`: carries the shape of a candidate conditional-execution region, including the test block, then/else blocks, join block, and metadata for `&&` / `||` chains.
- `noce_if_info`: carries the normalized form of a branch candidate for branchless rewrites, including `cond`, `rev_cond`, selected instructions, destination/source RTL, cost model fields, and the name of the successful transform.
- Global file state: `ifcvt_after_combine`, `have_cbranchcc4`, `num_possible_if_blocks`, `num_updated_if_blocks`, `num_true_changes`, and `cond_exec_changed_p`.
- Main driver functions:
  - `if_convert(bool after_combine)`
  - `rest_of_handle_if_conversion()`
  - `find_if_header(basic_block, int)`
- Major conversion entry points:
  - `noce_find_if_block(...)`
  - `noce_process_if_block(noce_if_info *)`
  - `cond_move_process_if_block(noce_if_info *)`
  - `cond_exec_find_if_block(ce_if_block *)`
  - `cond_exec_process_if_block(ce_if_block *, bool)`
  - `find_cond_trap(...)`
  - `find_if_case_1(...)`
  - `find_if_case_2(...)`
- Pass constructors:
  - `make_pass_rtl_ifcvt`
  - `make_pass_if_after_combine`
  - `make_pass_if_after_reload`

## Control Flow
`if_convert` is the top-level loop. It initializes dataflow support, computes postdominators, then repeatedly scans all basic blocks with `find_if_header` until a full pass makes no conditional-execution-related change. `find_if_header` first verifies that a block has exactly two simple successors with a fallthrough edge, then dispatches to different recognizers depending on reload state and target capabilities.

Before reload, `noce_find_if_block` recognizes canonical IF-THEN-ELSE-JOIN, IF-THEN-JOIN, and reversed IF-ELSE-JOIN shapes. It builds `noce_if_info`, extracts the condition with `noce_get_condition`, computes baseline jump cost, and tries `noce_process_if_block`. That routine validates then/else bodies, derives the `x = a` / `x = b` pattern, and then runs a prioritized transform sequence such as `noce_try_move`, `noce_try_ifelse_collapse`, `noce_try_store_flag`, `noce_try_bitop`, `noce_try_minmax`, `noce_try_abs`, `noce_try_cmove`, and arithmetic/bitmask variants. On success it emits replacement RTL, rewires edges, deletes obsolete blocks, and may merge the test and join blocks.

If generic noce conversion fails, pre-reload code can still try `cond_move_process_if_block`, which maps then/else register assignments and emits a set of conditional moves if the blocks are simple enough and the resulting sequence passes profitability checks.

After reload, `cond_exec_find_if_block` recognizes blocks suitable for predicated execution, including chained `&&` and `||` tests spread across fallthrough predecessor blocks. `cond_exec_process_if_block` isolates active instruction ranges, trims common head/tail sequences, builds true/false predicates, optionally combines predicates across multi-block tests, then asks `cond_exec_process_insns` to predicate each instruction range. Successful rewrites are committed as a change group and the CFG is merged through `merge_if_block`.

The file also contains narrower transformations:
- `find_cond_trap` turns a branch around a single trap block into a conditional trap.
- `find_if_case_1` and `find_if_case_2` speculate one side of a branch when instructions are cheap and either dead or safely predicable.
- `dead_or_predicable` performs the RTL motion and jump retargeting for those speculative cases.

## Dependencies
- RTL and CFG infrastructure: `rtl.h`, `cfgrtl.h`, `cfganal.h`, `cfgcleanup.h`, `rtl-iter.h`.
- Dataflow and liveness: `df.h`, `df_*` APIs, dominance/postdominance queries.
- Target hooks and machine description interfaces: `target.h`, `tm_p.h`, `optabs.h`, `recog.h`, `targetm.have_conditional_execution`, `targetm.max_noce_ifcvt_seq_cost`, `targetm.noce_conversion_profitable_p`, `targetm.gen_jump`.
- Cost/profitability helpers: `insn_cost`, `seq_cost`, branch probability APIs, `BRANCH_COST`, `profile_probability`.
- Pass framework: `tree-pass.h`, `rtl_opt_pass`.
- Diagnostics/debugging: `dump_file`, `dbgcnt`, `gcc_assert`, `gcc_checking_assert`.

## Integration Points
- Registered as three RTL passes: `ce1`, `ce2`, and `ce3`.
- Interacts with the dataflow engine by adding/removing live problems, marking blocks dirty, and requesting `TODO_df_finish`.
- Uses target hooks for profitability, conditional execution support, and low-level jump generation, so backend behavior strongly affects which transforms are legal.
- Updates CFG edges and block structure directly, then relies on later cleanup and verification (`cleanup_cfg`, `fixup_partitions`, `checking_verify_flow_info`).
- Emits debugging/progress statistics into the RTL dump stream, which is a primary way to inspect behavior.

## Risks
- The file is highly CFG-sensitive: wrong edge rewrites or stale labels can corrupt flow info.
- Many transforms speculate instructions; legality depends on no traps, no volatile behavior, register lifetime constraints, and target-specific small-register-class limitations.
- `noce_process_if_block` explicitly does not handle `cond_inverted`, so some syntactically similar cases are intentionally rejected.
- Multi-block `&&` / `||` handling depends on adjacency and simple jump structure; unexpected notes, tablejumps, or abnormal edges can block conversion.
- Profitability is heuristic. The code uses branch-cost estimates, probability scaling, and target hooks, so changes here can alter performance without obvious functional regressions.

## Test/Build Signals
- Pass presence in dumps: `ce1`, `ce2`, `ce3`.
- Runtime dump messages include block discovery, chosen transform names, number of converted instructions, and final conversion statistics.
- Safety signals are mostly internal checks: `verify_changes`, `apply_change_group`, `checking_verify_flow_info`, plus numerous `gcc_assert` and `gcc_checking_assert` guards.
- Build-time coupling is broad: this file depends on many RTL/backend headers, so API drift in CFG, DF, optabs, or target hooks will surface quickly as compile failures.
