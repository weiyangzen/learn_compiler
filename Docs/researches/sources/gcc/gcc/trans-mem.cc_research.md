# Research: sources/gcc/gcc/trans-mem.cc

## Purpose
`trans-mem.cc` is GCC's main transactional-memory lowering, optimization, diagnostics, and IPA orchestration implementation. It starts from `GIMPLE_TRANSACTION` regions, diagnoses illegal constructs in `transaction_safe` contexts, records transaction regions, rewrites memory accesses and calls into TM-aware builtins or clones, adds restart edges, performs TM-specific memory-operation optimization, and drives interprocedural clone creation and call redirection.

## Important APIs/data structures
- `get_attrs_for`, `is_tm_pure`, `is_tm_safe`, `is_tm_may_cancel_outer`, `is_tm_ending`, `is_tm_ending_fndecl`: classify declarations/types and calls using TM attributes and builtin flags.
- `record_tm_replacement`, `find_tm_replacement_function`, `tm_malloc_replacement`: maintain wrapper/replacement mappings for calls used inside transactions.
- `struct diagnose_tm`: carries state for front-end/high-GIMPLE validation of `transaction_safe`, outer, and relaxed transactions.
- `struct tm_region`: central region descriptor for nested transactions, holding region tree links, originating transaction/start statement, entry/restart blocks, exit blocks, and irrevocable blocks.
- `transaction_subcode_ior`: updates `gtransaction` subcode flags such as `GTMA_HAVE_ABORT`, `GTMA_HAVE_LOAD`, `GTMA_HAVE_STORE`, `GTMA_MAY_ENTER_IRREVOCABLE`, `GTMA_DOES_GO_IRREVOCABLE`.
- `build_tm_load`, `build_tm_store`-style helpers in the middle of the file: choose size/type-specific TM builtins for scalar/vector loads and stores.
- `struct tm_log_entry`, `tm_log_add`, `tm_log_emit`, `tm_log_emit_saves`, `tm_log_emit_restores`: implement save/restore or logging for thread-private memory instead of full barriers.
- `thread_private_new_memory`, `requires_barrier`: decide whether a dereference is non-local and therefore needs TM instrumentation.
- `execute_lower_tm`, `execute_tm_mark`, `pass_tm_edges::execute`, `execute_tm_memopt`, `ipa_tm_execute`: pass entry points for the major TM phases.
- `struct tm_memop`, `struct tm_memopt_bitmaps`: value-number TM memory operations and hold dataflow sets for read/write optimization.
- `struct tm_ipa_cg_data`: interprocedural summary attached to each `cgraph_node`, including clone pointer, transaction blocks, irrevocable blocks, call counts, and irrevocability state.

## Control flow
The file implements a multi-stage pipeline.

Early validation:
- `pass_diagnose_tm_blocks` walks high GIMPLE before full lowering.
- `diagnose_tm_1` checks calls, inline asm, nested outer/relaxed transactions, and volatile accesses.
- Unsafe direct/indirect calls in atomic transactions or `transaction_safe` functions are diagnosed immediately when they can be proven locally; some unmarked direct-call diagnostics are deferred to IPA.

Local transaction lowering:
- `execute_lower_tm` walks the function body with `lower_sequence_no_tm`.
- Nested transaction bodies are recursively lowered by `lower_transaction`.
- A transaction may be elided if it has no TM-relevant operations, or if it is nested and has no aborts.
- Surviving transactions get a `TRY_FINALLY` around the body so commit is guaranteed, plus labels for instrumented, uninstrumented, and "over" exits as needed.

Region discovery and gating:
- `gate_tm_init` computes dominance, initializes the bitmap obstack, and builds the `tm_region` tree with `tm_region_init`.
- `tm_region_init_0` allocates new nested regions when a `GIMPLE_TRANSACTION` terminator is found.
- `tm_region_init_1` scans blocks backward to mark commit exits and `TM_IRREVOCABLE` blocks.
- If no TM regions exist in a normal function, later TM passes are skipped.

Mark/expansion phase:
- `execute_tm_mark` generates temporary TM state values per region, initializes logging, maps BBs to regions, and expands memory operations/calls in instrumented blocks.
- Memory accesses are converted to TM builtins only when `requires_barrier` says the accessed storage is non-local; thread-private addresses go into save/restore or log structures instead.
- Inner-region flags are propagated outward with `propagate_tm_flags_out`.
- Regions are then expanded from `GIMPLE_TRANSACTION` into runtime calls such as `BUILT_IN_TM_START`, with deferred edge insertions committed at the end.

CFG edge completion:
- `pass_tm_edges::execute` revisits TM builtins and aborts after mark-time rewriting.
- `expand_block_edges` splits blocks as needed and adds abnormal restart edges back to the outermost transaction or the appropriate outer-transaction target for `AR_OUTERABORT`.
- Tail-call annotations on TM builtins are cleared because restart edges invalidate them.

TM memory optimization:
- `execute_tm_memopt` iterates each top-level TM region independently.
- `tm_memopt_accumulate_memops` value-numbers TM loads/stores by address.
- `tm_memopt_compute_available` and `tm_memopt_compute_antic` solve forward/backward bitmap dataflow.
- `tm_memopt_transform_blocks` rewrites simple loads/stores to specialized runtime variants for RAR, RAW, RFW, WAR, and WAW patterns.

IPA phase:
- `ipa_tm_execute` builds callgraph-side summaries, scans transactional regions and hypothetical clone bodies, propagates irrevocability, diagnoses unresolved unsafe calls, creates transactional clones when justified, redirects calls, and inserts `TM_IRREVOCABLE` calls or runtime `TM_GETTMCLONE*` lookups where static clones are unavailable.
- Clone transformation is split between `ipa_tm_transform_transaction` for normal functions' transaction regions and `ipa_tm_transform_clone` for the clone bodies themselves.

## Dependencies
- GIMPLE/SSA infrastructure: `gimple.h`, `ssa.h`, `gimple-iterator.h`, `gimple-walk.h`, `tree-into-ssa.h`, `tree-cfg.h`, `tree-eh.h`.
- Callgraph/IPA infrastructure: `cgraph.h`, `symbol-summary.h`, `symtab-thunks.h`, versioning helpers, alias traversal.
- Target/runtime-facing pieces: `target.h`, `calls.h`, `output.h`, builtin declarations for TM runtime entry points.
- Diagnostics and language hooks: `diagnostic-core.h`, `langhooks.h`, `demangle.h`.
- Memory/dataflow helpers: `alloc-pool.h`, bitmap obstacks, dominance info, CFG loop/query helpers.
- Public TM declarations from `trans-mem.h` and generated GC metadata via `gt-trans-mem.h`.

## Integration points
- Front ends emit `TRANSACTION_EXPR` and later `GIMPLE_TRANSACTION`; this file owns subsequent lowering.
- `gimplify.cc` and `pass_lower_eh` are assumed to have prepared GIMPLE/EH structure as described in the file header comments.
- TM runtime builtin families are the primary backend/runtime integration: start, commit, abort, irrevocable, load/store/log, and clone lookup builtins.
- Other optimization passes consume the transformed CFG/SSA after `TODO_update_ssa` in mark and edge phases.
- `cgraph_node::tm_may_enter_irr` and clone pairs influence later IPA and call expansion decisions outside this file.
- The header API is used by front ends and other passes to record replacements and query TM safety/purity status.

## Risks
- The file mixes front-end validation, CFG surgery, SSA updates, runtime ABI selection, and IPA cloning in one large unit; regressions can surface far from the edited logic.
- Many decisions depend on dominance and region reconstruction. Any mismatch between CFG shape and `tm_region` bookkeeping can misplace restart edges or irrevocable propagation.
- Thread-private memory handling is heuristic and path-sensitive; incorrect `requires_barrier` or `thread_private_new_memory` decisions could silently under-instrument memory.
- The TM memopt pass value-numbers addresses with `operand_equal_p`; aliasing or equivalent-address corner cases could miss optimizations or apply overly aggressive variants.
- IPA behavior depends on node availability, alias handling, and cloneability. Cross-TU/interposable functions are conservatively treated as irrevocable in several cases.
- Several comments explicitly note questionable or incomplete behavior (`asm` waiver support, wrapper marking behavior, diagnostics deferral), so the file already carries acknowledged design debt.

## Test/build signals
- Pass registration points are explicit: `make_pass_diagnose_tm_blocks`, `make_pass_lower_tm`, `make_pass_tm_init`, `make_pass_tm_mark`, `make_pass_tm_edges`, `make_pass_tm_memopt`, `make_pass_ipa_tm`.
- Debug/dump hooks are extensive: `dump_file` logging for assumption summaries, TM logging decisions, memopt sets, transformed statements, and irrevocable block reports.
- `gcc_assert`, `gcc_checking_assert`, and `gcc_unreachable` are used heavily around CFG invariants, clone lookups, and builtin classification.
- `TODO_update_ssa` is returned by the mark/edge passes and conditionally by IPA call rewriting, which is a strong build signal that subsequent SSA verification matters.
- Successful integration depends on TM builtins existing for the chosen scalar/vector widths; some helpers explicitly fall back when exact builtins are unavailable.
