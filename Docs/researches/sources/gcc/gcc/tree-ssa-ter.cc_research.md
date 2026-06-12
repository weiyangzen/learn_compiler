# Research: sources/gcc/gcc/tree-ssa-ter.cc

## Purpose
`tree-ssa-ter.cc` implements Temporary Expression Replacement (TER) during out-of-SSA. Its goal is to replace a single-use SSA name with its defining expression when that substitution is safe within the current basic block. The resulting larger expressions give later RTL expansion a better view of the computation.

## Important APIs and data structures
The core structure is `temp_expr_table`. It tracks:
- `partition_dependencies`: for each SSA version, the coalescing partitions that would invalidate its replacement expression.
- `replaceable_expressions`: bitmap of SSA versions approved for substitution.
- `expr_decl_uids`: base variable UIDs appearing in a candidate expression, used to avoid useless growth such as repeated self-accumulation.
- `kill_list`: per-partition sets of expressions invalidated by writes to that partition.
- `virtual_partition`: synthetic partition summarizing VUSE/VDEF dependence.
- `partition_in_use`: bitmap of active kill lists.
- `new_replaceable_dependencies`: temporary staging area for dependency propagation through nested replaceable expressions.
- `num_in_part`, `call_cnt`, and `reg_vars_cnt`: supporting data for coalescing-aware safety checks.

Important helper routines include `new_temp_expr_table`, `free_temp_expr_table`, `add_dependence`, `process_replaceable`, `kill_expr`, `find_replaceable_in_bb`, and the exported `find_replaceable_exprs`.

## Control flow
The external driver is `find_replaceable_exprs(var_map map)`. It initializes a bitmap obstack, allocates a `temp_expr_table`, scans every basic block independently with `find_replaceable_in_bb`, asserts that per-block kill tracking is fully drained, then returns the bitmap of replaceable SSA versions.

`find_replaceable_in_bb` performs a forward walk over one basic block. For each statement it:
1. Decides whether the statement itself is a TER candidate using `ter_is_replaceable_p`.
2. Processes uses first, because a use may finish an already-tracked expression.
3. Rejects substitution when it would create bad root-variable growth, overlap a clobbering store/load pattern, cross a relevant call/trap boundary, or cross local register-variable assignments.
4. Kills active expressions whose dependent partitions are written by the current statement.
5. Updates coarse counters for ordinary calls and hard-register variable assignments.
6. If the current statement is a replaceable definition, installs it into the table with `process_replaceable`.
7. Clears temporary dependency staging and kills all virtual-dependent expressions when a VDEF appears.

The dataflow is entirely intrablock. There is no attempt to keep information across basic blocks; the comments explicitly say TER makes one block-local pass and does not track cross-block state.

## Dependencies
The file depends on the out-of-SSA variable partition map (`var_map`, `var_to_partition`, `num_var_partitions`) and on SSA-use information (`single_imm_use`, `FOR_EACH_SSA_TREE_OPERAND`, `SSA_NAME_DEF_STMT`). Safety decisions also rely on aliasing/clobber queries such as `stmt_may_clobber_ref_p` and on statement classification helpers like `ssa_is_replaceable_p`, `gimple_vuse`, `gimple_vdef`, and `gimple_could_trap_p`.

Memory management is bitmap-heavy and uses a dedicated `bitmap_obstack` for the many transient dependency sets. The final `replaceable_expressions` bitmap is intentionally allocated on the default obstack because it escapes the file.

## Integration points
The file exports two functions declared in the paired header:
- `find_replaceable_exprs(var_map)` returns the bitmap of SSA versions to be substituted.
- `dump_replaceable_exprs(FILE *, bitmap)` prints the chosen substitutions.

The implementation is clearly designed to feed the out-of-SSA pipeline rather than perform rewriting itself. It identifies eligible definitions and relies on later code in out-of-SSA/expansion to actually materialize replacements and assign normal variables.

`debug_ter` is another practical integration point for diagnostics. It exposes the entire temporary table state, including dependency partitions and active kill lists, which is useful when TER interacts badly with coalescing.

## Risks
The dominant risk is incorrect substitution after coalescing. The whole partition-dependency system exists because two different SSA names can share one eventual location after out-of-SSA, so a later write in the same partition can invalidate a seemingly safe expression.

Other sensitive areas include:
- Load/store overlap detection around memory-referencing expressions, especially when calls or inline asm are involved.
- The coarse `virtual_partition`, which deliberately kills every expression with a virtual dependency after any VDEF. That is safe but pessimistic.
- The `call_cnt` and `reg_vars_cnt` barriers, which are narrow heuristics for avoiding lifetime and libcall hazards rather than full semantic modeling.
- The same-root-variable growth suppression, which avoids pathological expansion but can also prevent profitable substitutions.

Because TER runs late, mistakes tend to surface as RTL expansion bugs or wrong-code around coalesced names rather than obvious SSA breakage.

## Test/build signals
The exported surface is small and easy to instrument: `find_replaceable_exprs` plus `dump_replaceable_exprs`. The file contains internal consistency assertions in `free_temp_expr_table` and at block boundaries in `find_replaceable_exprs`, which are useful debugging signals when kill-list cleanup goes wrong.

Commentary in the file points to historical regressions and coverage targets: self-accumulating expressions (`PR tree-optimization/17549`), clobbering libcalls (`PR 70184`), and trapping-expression motion (`PRs 102129 and 33593`). Those comments strongly suggest tests should exercise calls, memory loads/stores, virtual operands, coalesced partitions, and debug/non-optimized builds where statement loci must match.
