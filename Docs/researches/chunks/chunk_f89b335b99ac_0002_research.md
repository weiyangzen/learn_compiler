# Chunk Research: chunk_f89b335b99ac_0002

Source path: `sources/gcc/gcc/gimple-lower-bitint.cc`
Line range: 8244-8411

## Scope And Role

This chunk is the final tail of GCC's `_BitInt` GIMPLE lowering implementation and the pass factory registration for the normal and `-O0` variants of the lowering pass. It starts inside cleanup code that removes obsolete large/huge `_BitInt` SSA definitions, then commits delayed edge insertions, repairs arguments for `ECF_RETURNS_TWICE` calls, returns the pass TODO flags, and defines the two `gimple_opt_pass` wrappers that call `gimple_lower_bitint()`.

The function body visible here is part of `static unsigned int gimple_lower_bitint(void)`, which is the source file's lowering entry point. The chunk does not contain the main lowering transforms themselves; those happen earlier and feed state into this final cleanup/repair stage.

## APIs And Entry Points

Visible pass APIs and constructors:

- `pass_data_lower_bitint`: pass metadata for `"bitintlower"`, a GIMPLE pass requiring `PROP_ssa` and providing `PROP_gimple_lbitint`.
- `pass_lower_bitint`: `gimple_opt_pass` subclass whose `clone()` creates another `pass_lower_bitint` and whose `execute(function *)` calls `gimple_lower_bitint()`.
- `make_pass_lower_bitint(gcc::context *ctxt)`: exported factory returning a new `pass_lower_bitint`.
- `pass_data_lower_bitint_O0`: pass metadata for `"bitintlower0"`, a GIMPLE pass requiring only `PROP_cfg` and providing `PROP_gimple_lbitint`.
- `pass_lower_bitint_O0`: `gimple_opt_pass` subclass with a `gate(function *)` and `execute(function *)`.
- `make_pass_lower_bitint_O0(gcc::context *ctxt)`: exported factory returning a new `pass_lower_bitint_O0`.

The normal and `-O0` pass variants both call the same implementation, `gimple_lower_bitint()`. The `-O0` variant's `gate()` returns true only when the current function does not already have `PROP_gimple_lbitint`, because this fallback pass is intended to run even when normal optimization passes are skipped due to errors.

## Control Flow

The chunk opens in the tail of a loop over SSA names. For each non-preserved large/huge `_BitInt` SSA name whose defining statement has been removed or invalidated, the code:

- removes the defining statement from its block when applicable,
- restores `flag_var_tracking_assignments`,
- lazily creates one shared `GIMPLE_NOP`,
- rewrites `SSA_NAME_DEF_STMT(s)` to that NOP,
- releases the SSA name.

After this cleanup, the pass disables ranger state with `disable_ranger(cfun)` when optimizing. If earlier lowering queued edge insertions, `gsi_commit_edge_inserts()` is called to materialize them.

The next block repairs `large_huge.m_returns_twice_calls`. Earlier lowering temporarily inserted large/huge `_BitInt` call argument materialization statements before calls that may return twice. That placement is invalid for calls in blocks with abnormal predecessors, so this chunk repeatedly pops each saved call statement and:

- walks from `gsi_after_labels(gimple_bb(stmt))` to the call,
- skips debug statements,
- collects and removes non-debug argument statements before the call,
- reinserts each collected argument statement immediately before the call,
- discovers the normal predecessor edge and abnormal predecessor edge of the call block,
- creates a PHI result copied from the argument SSA name,
- adds the real argument value on the normal edge,
- creates a temporary default-definition SSA value for the abnormal edge,
- marks the abnormal-edge input and PHI result with `SSA_NAME_OCCURS_IN_ABNORMAL_PHI`,
- rewrites all non-PHI uses of the original argument LHS in the call to the PHI result,
- calls `update_stmt(stmt)` after all argument rewrites for that call.

The control-flow repair assumes the call block has exactly two predecessors: one normal edge and one `EDGE_ABNORMAL` edge. The code swaps the initially selected predecessor variables when needed and checks the final edge classification with `gcc_checking_assert`.

After `gimple_lower_bitint()` returns `ret`, the chunk moves into anonymous namespaces that define pass metadata and pass classes. The normal pass has no gate in this chunk. The `-O0` pass has a gate that avoids rerunning after `PROP_gimple_lbitint` is already present.

## State And Invariants

Important local and global state visible in this chunk:

- `large_huge.m_returns_twice_calls` is a vector of call statements collected earlier by `bitint_large_huge::lower_call()` when a call has `ECF_RETURNS_TWICE`, a large/huge `_BitInt` argument materialization statement, and a block with an abnormal predecessor.
- `arg_stmts` temporarily holds removed argument materialization assignments for one returns-twice call.
- `edge_insertions` records whether earlier code used edge insertion APIs and therefore needs `gsi_commit_edge_inserts()`.
- `ret` is the pass result returned from `gimple_lower_bitint()`.
- `cfun` is used for ranger disabling and default SSA definition creation.
- `PROP_gimple_lbitint` is the property provided by both pass variants and tested by the `-O0` gate.
- `flag_var_tracking_assignments` is temporarily restored around statement removal in the opening cleanup fragment.

Key invariants:

- The returns-twice repair block expects every collected `arg_stmts` element to be an assignment whose LHS is the argument SSA name consumed by the call.
- Non-debug statements before a tracked returns-twice call in the call's block are treated as temporary argument statements and moved; unrelated non-debug statements in that region would violate the assumption.
- The abnormal edge input to the PHI is intentionally a fresh default definition of a temporary variable and has uninitialized warnings suppressed, because the call's second return path cannot reuse the pre-call argument computation.
- SSA use rewriting is limited to uses of the original argument LHS in the call statement, except the newly created PHI is skipped.
- The normal pass requires SSA form, while the `-O0` pass only requires CFG availability; `gimple_lower_bitint()` must therefore tolerate the lower property and pass position associated with both schedules.

## Dependencies

This chunk depends on earlier definitions and GCC middle-end APIs:

- `_BitInt` lowering state from `struct bitint_large_huge`, especially `m_returns_twice_calls`; the struct is defined earlier in the file and releases this vector in its destructor.
- Earlier lowering logic that sets `edge_insertions`, fills `m_returns_twice_calls`, preserves call arguments in `m_preserved`, and creates/replaces large/huge `_BitInt` SSA names.
- GIMPLE iterator and mutation APIs: `gsi_after_labels`, `gsi_stmt`, `gsi_next`, `gsi_remove`, `gsi_safe_insert_before`, `gsi_commit_edge_inserts`, and `update_stmt`.
- SSA and PHI APIs: `SSA_NAME_DEF_STMT`, `release_ssa_name`, `copy_ssa_name`, `create_phi_node`, `add_phi_arg`, `get_or_create_ssa_default_def`, immediate-use iteration macros, and `SET_USE`.
- CFG APIs and flags: `gimple_bb`, `EDGE_COUNT`, `EDGE_PRED`, `EDGE_ABNORMAL`, `basic_block`, and `edge`.
- Diagnostics and variable helpers: `create_tmp_reg`, `suppress_warning`, and `OPT_Wuninitialized`.
- Pass framework types: `pass_data`, `gimple_opt_pass`, `gcc::context`, `opt_pass`, `function`, `GIMPLE_PASS`, `PROP_ssa`, `PROP_cfg`, and `PROP_gimple_lbitint`.

External registration of `make_pass_lower_bitint()` and `make_pass_lower_bitint_O0()` occurs outside this chunk through GCC's pass manager setup and declarations in `tree-pass.h`.

## Risks And Edge Cases

- The chunk starts mid-cleanup block, so the exact loop bounds, preservation tests, and statement-removal preconditions are defined before line 8244.
- The returns-twice repair is structurally strict: it asserts exactly two predecessor edges and exactly one abnormal predecessor. More complex CFG shapes around `returns_twice` calls would fail checking builds.
- The scan from labels to the call removes every non-debug statement before the call in the block. Correctness depends on earlier code ensuring only temporary argument materialization statements occupy that region.
- The code creates default definitions for abnormal PHI inputs and suppresses uninitialized warnings on their backing temporaries. This is intentional but fragile if later consumers assume meaningful values on abnormal returns.
- `SSA_NAME_OCCURS_IN_ABNORMAL_PHI` must be set on both the abnormal input and PHI result; missing either can break SSA assumptions for abnormal edges.
- `disable_ranger(cfun)` is conditional on `optimize`; earlier transformations must have kept ranger state consistent until this final invalidation point.
- Both pass variants provide `PROP_gimple_lbitint`; if scheduling allowed both to run without the `-O0` gate, duplicate lowering would be possible. The normal pass shown here has no local gate, so pass-manager placement matters.

## Unresolved Cross-Chunk References

- The opening cleanup fragment depends on code immediately before line 8244 that identifies large/huge `_BitInt` SSA names, skips preserved names, and removes or releases their defining statements.
- The main body of `gimple_lower_bitint()` starts earlier at line 7013 and contains the discovery, switch handling, lowering, partitioning, and edge-insertion logic that produces the state consumed here.
- `bitint_large_huge::lower_call()` around line 6141 is the visible earlier producer of `m_returns_twice_calls`, but the full lowering of call arguments and results is outside this chunk.
- Pass registration order, including where `"bitintlower"` and `"bitintlower0"` are inserted into GCC's pass pipeline, is not visible here.
- The declarations of `PROP_gimple_lbitint` and the pass factory prototypes are outside this source range, notably in GCC pass framework headers.
