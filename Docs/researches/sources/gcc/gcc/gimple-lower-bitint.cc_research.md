# Research: sources/gcc/gcc/gimple-lower-bitint.cc

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_2205c9e08cfc_0001: lines 1-8243
- chunk_f89b335b99ac_0002: lines 8244-8411

## Synthesized Findings

### chunk_2205c9e08cfc_0001 lines 1-8243

# Chunk Research: chunk_2205c9e08cfc_0001

Source: `sources/gcc/gcc/gimple-lower-bitint.cc`
Line range: 1-8243

## Scope

This chunk contains nearly all implementation logic for GCC's GIMPLE `_BitInt(N)` lowering pass. It covers precision classification, middle `_BitInt` cast lowering, large/huge `_BitInt` lowering into limb operations, coalescing support, PHI repair, call/asm handling, and the `gimple_lower_bitint` optimization-pass entry point. The only visible code outside this chunk is the final pass wrapper registration after line 8243.

## APIs and Entry Points

- `bitint_precision_kind(int)` and `bitint_precision_kind(tree)` classify `_BitInt` precision into `small`, `middle`, `large`, or `huge` using `targetm.c.bitint_type_info`, `MAX_FIXED_MODE_SIZE`, limb mode, ABI limb mode, endian layout, and extension policy.
- `bitint_min_cst_precision(tree, int&)` computes how many low bits of an integer constant must be materialized and whether upper bits are zero- or sign-filled.
- `maybe_cast_middle_bitint(gimple_stmt_iterator *, tree, tree&)` rewrites middle `_BitInt` operands through same-precision `INTEGER_TYPE` SSA names.
- `mergeable_op(gimple *)`, `comparison_op(gimple *, tree *, tree *)`, and `optimizable_arith_overflow(gimple *)` are predicates that decide whether a statement can be lowered per limb, as a comparison, or as a compact overflow builtin pattern.
- `bitint_large_huge` is the central lowering engine. Its public methods lower operands, loads, casts, shifts, multiplication/division, float conversions, overflow builtins, bit queries, calls, asm, and generic statements.
- `bitint_dom_walker` checks whether large/huge `_BitInt` loads can be sunk into all uses without violating memory/VUSE ordering.
- `build_bitint_stmt_ssa_conflicts(...)` is an exported helper for SSA coalescing conflict construction. It mirrors and customizes tree-ssa-coalesce behavior for large/huge `_BitInt` values.
- `gimple_lower_bitint()` is the pass body. It scans SSA names and statements, rewrites unsupported constructs, computes backing storage for large/huge SSA names, lowers statements in reverse block order, patches PHIs, cleans up obsolete SSA names, and handles special returns-twice calls.

## Control Flow

The pass first initializes global classification caches and scans `num_ssa_names` for any non-small `_BitInt` or memory/float corner cases involving large constants. If none are found, it returns without changes.

Before full lowering, switches using large/huge `_BitInt` indices are grouped or expanded with `tree_switch_conversion::switch_decision_tree`; CFG and SSA are cleaned when expansion changes the graph.

The main discovery phase walks SSA names from the first large/huge candidate. It:

- Marks SSA names that require backing storage in `large_huge.m_names`.
- Allows single-use mergeable definitions to be omitted from `m_names` so they can be recomputed at the final use site.
- Rewrites unsupported high-level operations, including rotates into shifts/or, `ABS`, `MIN`, `MAX`, and `COND_EXPR` into branches and PHIs.
- Tracks loads eligible for sinking in `m_loads`.
- Detects parameter/result `_BitInt` names that must map to their original declarations.

If large/huge lowering is needed, the pass computes dominators, optionally enables ranger, runs `bitint_dom_walker` for load sinking, builds the unsigned limb type, coalesces marked SSA names with `init_var_map`/`coalesce_ssa_name`, and assigns each partition a backing decl or parameter/result decl.

Lowering then proceeds over basic blocks in reverse order. For each relevant statement:

- Middle `_BitInt` operations are rewritten by casting operands to nonstandard integer SSA names and casting results back.
- Large/huge statements are dispatched to `bitint_large_huge::lower_stmt`.
- Large/huge PHIs are replaced by edge assignments into backing variables, including compact constant materialization plus zero/sign extension for the remaining limbs.

Finally, obsolete large/huge SSA defining statements are removed unless preserved for calls, ranger is disabled, edge insertions are committed, and temporary argument materialization for `ECF_RETURNS_TWICE` calls is moved into legal positions with abnormal-edge PHIs.

## `bitint_large_huge` State

The lowering object keeps the per-pass storage model and the per-statement emission state:

- `m_names`, `m_loads`, `m_preserved`, and `m_single_use_names` track which SSA names require backing storage, which loads can be sunk, which call arguments/results must remain, and where storage-end clobbers may be emitted.
- `m_map` and `m_vars` map SSA partitions to concrete decls used as limb arrays or original ABI-visible decls.
- `m_limb_type` and `m_limb_size` define the scalar limb storage type.
- `m_gsi`, `m_loc`, `m_after_stmt`, `m_init_gsi`, `m_bb`, and `m_preheader_bb` maintain insertion position, source location, clobber position, loop init point, current loop header, and loop preheader.
- `m_first`, `m_data`, and `m_data_cnt` allow operand and statement handlers to cache values across repeated limb visits.
- `m_upwards`, `m_upwards_2limb`, and `m_var_msb` describe iteration direction and whether nonconstant indexing can touch the most significant partial limb.
- `m_cast_conditional` and `m_bitfld_load` coordinate conditional widening casts with bit-field loads.
- `m_returns_twice_calls` records calls whose large/huge argument temporaries need later PHI repair.

The state machine is intentionally shared across recursive `handle_operand` and `handle_stmt` calls. Many helpers assume `m_first` and `m_data_cnt` are reset by the caller at each top-level limb iteration.

## Limb Access and Operand Lowering

`limb_access_type` chooses the type for a limb, using a partial-width type for the most significant partial limb when needed. `limb_access` builds a `MEM_REF`, adjusted `MEM_REF`, or `ARRAY_REF` into the backing object, respecting address spaces, volatile/notrap flags, endian offset adjustments, ABI extension, and optional cast suppression for EH loads.

`handle_operand` lowers either an SSA name or integer constant for a requested limb index. SSA names backed by `m_vars` become loads from the assigned partition; mergeable SSA names recurse into their defining statement. Default definitions get synthetic default limb values. Integer constants are emitted as immediate limbs, compact `.rodata` constants, conditional extension code, or loop PHIs depending on index constness, endian layout, significant precision, and two-limb huge-loop mode.

`handle_stmt` delegates mergeable assignments to per-limb handlers for bitwise ops, plus/minus with carry/borrow, negation, short left shifts, casts, view-converts, `BIT_FIELD_REF`, loads, and simple copies/constants.

## Specialized Lowering Paths

- Add/sub/negate use `handle_plus_minus`, preferring `IFN_UADDC`/`IFN_USUBC` when target optabs exist, otherwise using overflow internal functions or widened arithmetic with cached carry/borrow state.
- Left shifts by a constant less than one limb are mergeable through `handle_lshift`; other shifts are handled by `lower_shift_stmt` using loops, cross-limb carry fragments, zero/sign extension, and ABI padding writes.
- Casts between large/huge `_BitInt` types are handled in `handle_cast`, including widening, truncation, signed extension, endian index adjustment, and conditional code for boundary limbs. Casts from normal integral or middle `_BitInt` values assert the source fits in at most two limbs.
- Bit-field loads and stores have dedicated code for aligned little-endian cases, representative fields, bit-offset shifts, partial final limbs, and EH duplication.
- Multiplication, division, and modulo use `IFN_MULBITINT` and `IFN_DIVMODBITINT` after `handle_operand_addr` materializes input addresses and effective signed/unsigned precisions.
- Float conversions use `IFN_FLOATTOBITINT` and `IFN_BITINTTOFLOAT`, with a half/bfloat-to-float shortcut when `SFmode` is IEEE single.
- Arithmetic overflow lowering handles `.ADD_OVERFLOW`, `.SUB_OVERFLOW`, `.MUL_OVERFLOW`, and UBSAN variants. Add/sub can be expanded limb-wise with overflow-bit extraction; multiplication delegates the product to `IFN_MULBITINT` then checks high bits. `finish_arith_overflow` writes result and overflow flag into complex results, backing objects, normal integral results, or UBSAN calls.
- Complex part extraction and construction copy real/imag limb arrays out of or into complex backing storage.
- Bit queries lower `.CLZ`, `.CTZ`, `.CLRSB`, `.FFS`, `.PARITY`, and `.POPCOUNT` by scanning limbs in the necessary direction and then calling the matching scalar built-in on the decisive or accumulated limb.
- Calls rewrite large/huge `_BitInt` arguments into SSA values loaded from backing decls, preserve those SSA names, map large/huge call lhs directly to backing storage, and special-case internal functions.
- Inline asm rewrites large/huge SSA outputs and inputs to backing variables or addressable temporaries.

## Dependencies

This chunk depends heavily on GCC GIMPLE, SSA, CFG, dominance, range, coalescing, target, and tree APIs included at the top of the file. Important external facilities include:

- Target `_BitInt` ABI data from `targetm.c.bitint_type_info`.
- Internal functions such as `IFN_UADDC`, `IFN_USUBC`, `IFN_MULBITINT`, `IFN_DIVMODBITINT`, `IFN_FLOATTOBITINT`, `IFN_BITINTTOFLOAT`, arithmetic overflow IFNs, UBSAN IFNs, and bit-query IFNs.
- Built-ins such as `memset`, `memmove`, `clz`, `ctz`, `ffs`, `clrsb`, `parity`, and `popcount` variants.
- SSA/coalescing utilities: `init_var_map`, `coalesce_ssa_name`, `partition_view_normal`, `var_to_partition`, `build_bitint_stmt_ssa_conflicts`.
- CFG utilities: `split_block`, `make_edge`, PHI creation, dominator updates, loop allocation, edge insertions, cleanup, and EH duplication.
- Ranger APIs for range-derived precision when optimization is enabled.
- UBSAN helper `ubsan_build_overflow_builtin`.

## Risks and Invariants

- Many paths assert that normal integral sources fit into no more than two limbs. Targets with unusually small limb modes or wider scalar integer modes would need additional handling.
- Endian handling is pervasive and fragile. Big-endian paths frequently adjust indexes, memory offsets, and conflict behavior; several cases intentionally force additional coalescing conflicts.
- `bitint_ext_full` currently asserts ABI limb precision is exactly twice limb precision and not big-endian.
- CFG construction manually creates diamonds, loops, EH edges, dominators, PHIs, and probabilities. Incorrect insertion-point state can produce malformed GIMPLE or stale dominance.
- `m_first`/`m_data_cnt` coordination is critical. Recursive operand lowering assumes each repeated limb visit consumes exactly the same cached state slots.
- Bit-field lowering depends on constant field bit offsets and representative fields; non-byte-aligned and big-endian cases are more complex and have narrower supported paths.
- Load sinking relies on VUSE walking with a fixed limit and alias checks. Missed aliasing can force conservative backing storage; incorrect alias reasoning would be unsafe.
- Arithmetic overflow precision logic depends on ranger results and sign/zero extension conventions. Padding limbs for partial or ABI-extended values must be explicitly normalized.
- Returns-twice calls temporarily create invalid IL and are repaired at the end. If later code observes the temporary state, it would be problematic; this pass keeps the repair local before returning.
- Statement removal disables VTA temporarily for obsolete large/huge defs, indicating debug info interactions are sensitive.

## Unresolved Cross-Chunk References

- Lines after 8243 define `pass_data_lower_bitint`, `pass_lower_bitint`, `make_pass_lower_bitint`, `pass_data_lower_bitint_O0`, `pass_lower_bitint_O0`, and `make_pass_lower_bitint_O0`. This chunk reaches the end of `gimple_lower_bitint` but not the final pass class wrappers.
- The public declaration and consumers of `build_bitint_stmt_ssa_conflicts` are outside this source chunk, likely in headers and tree-ssa-coalesce integration.
- Target hook behavior, internal function expansion, libgcc helpers, ranger implementation, switch conversion, and UBSAN builder semantics are external to this file and determine several correctness boundaries.
- The exact scheduling of the normal and O0 passes is outside the chunk; only the shared execution body is visible here.


### chunk_f89b335b99ac_0002 lines 8244-8411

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

