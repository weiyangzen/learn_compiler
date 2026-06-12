# Research: sources/gcc/gcc/ree.cc

## Purpose
`ree.cc` implements the RTL Redundant Extension Elimination pass. It looks for sign- and zero-extension instructions that can be absorbed into their reaching definitions, removing now-redundant extension insns after register allocation.

## Important APIs/Data Structures
- `struct ext_cand`: candidate extension record holding the SET expression, extension opcode, widened mode, and owning insn.
- `struct ext_modified` and `enum ext_modified_kind`: per-insn bookkeeping describing how an insn has already been widened and whether it is slated for deletion.
- `class ext_state`: reusable work vectors for reaching definitions, conditional-copy chains, modified insns, and traversal worklists.
- Definition/use helpers: `get_defs`, `get_uses`, `make_defs_and_copies_lists`.
- Rewrite helpers: `combine_set_extension`, `transform_ifelse`, `merge_def_and_ext`, `combine_reaching_defs`.
- Candidate discovery and pass driver: `add_removable_extension`, `find_removable_extensions`, `find_and_remove_re`, `rest_of_handle_ree`, `pass_ree`.

## Control Flow
The pass starts in `rest_of_handle_ree`, which runs `find_and_remove_re`. That routine enables the needed dataflow problems (`UD`, `DU`, and MIR), analyzes the function, and scans for candidate instructions of the form `set (reg wide) (zero_extend/sign_extend (reg narrow))`.

Candidate discovery filters out unsafe cases: fixed registers, possibly uninitialized zero-extends, missing reaching definitions, conflicting extension chains, vector uses that cannot all be rewritten, and hard-register-width mismatches. For each surviving candidate, `combine_reaching_defs` builds a closure over reaching definitions, treating conditional moves specially by recursively chasing their source definitions. It then uses `validate_change` groups plus recognizer revalidation from `recog.cc` to attempt an all-or-nothing rewrite of every relevant definition, optionally widening conditional moves and updating `REG_EQUAL`/`REG_EQUIV` notes. If the grouped rewrite succeeds, the original extension insn is queued for deletion and, in copy-required cases, a compensating move is emitted after the defining insn. Finally, the pass deletes the redundant extensions in one sweep.

## Dependencies
- GCC RTL, target hooks, and dataflow (`df`) infrastructure.
- Recognizer/edit machinery from `recog.h`, especially `validate_change`, `apply_change_group`, `recog_memoized`, and `constrain_operands`.
- Register and mode utilities such as `hard_regno_nregs`, `targetm.hard_regno_mode_ok`, `GET_MODE_UNIT_SIZE`, and `WORD_REGISTER_OPERATIONS`.
- CFG and pass infrastructure via `tree-pass.h`.

## Integration Points
- Runs as RTL pass `"ree"` when `optimize > 0` and `flag_ree` are enabled.
- Consumes dataflow facts about reaching defs/uses after register allocation, so it is tightly coupled to post-RA RTL state.
- Relies on backend machine descriptions to recognize widened definitions; the optimization is only profitable if the merged insn still matches a legal target pattern.
- Updates/removes `REG_EQUAL` and `REG_EQUIV` notes so downstream passes and debug info do not see stale equivalence metadata.

## Risks
- The transformation is intentionally all-or-nothing; one non-mergeable definition cancels the whole candidate, leaving optimization opportunities unrealized.
- Hard-register mode changes can be unsafe on some targets, especially with implicit wider writes, vector modes, or overlapping register assignments.
- Conditional-copy handling is specialized and conservative; unsupported patterns intentionally fail rather than risk semantic drift.
- Zero-extend elimination is sensitive to uninitialized-value semantics, so incorrect dataflow facts would make this pass unsound.
- Copy-required cases are particularly delicate because they rewrite def-use structure and insert new instructions.

## Test/Build Signals
- The file contains verbose dump support for successful and failed merges, which is useful in RTL dump-based testing.
- Pass completion requests `TODO_df_finish`, reflecting that it mutates RTL in ways dataflow must reconcile.
- Safety relies on recognizer revalidation, `gcc_assert`, and conservative bailouts rather than embedded unit tests.
- No local test code is present; confidence comes from target-specific RTL regression tests and generated assembly comparisons on architectures that benefit from implicit extension behavior.
