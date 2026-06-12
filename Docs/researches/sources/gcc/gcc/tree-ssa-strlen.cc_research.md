# Research: sources/gcc/gcc/tree-ssa-strlen.cc

## Purpose

`tree-ssa-strlen.cc` implements GCC's tree-SSA string-length optimization and related diagnostics. It tracks per-pointer string facts across the dominator tree, folds calls such as `strlen`, `strchr`, `memcpy`, and `strcat` when lengths are known, infers ranges for length-like values, and issues overflow/truncation warnings when string bounds are suspicious.

## Important APIs and Data Structures

- Core global pass state:
  - `ssa_ver_to_stridx` maps SSA-name versions to tracked string indices.
  - `max_stridx` tracks the next string-info slot.
  - `strlen_optimize` distinguishes optimization mode from warning-only mode.
  - `stridx_to_strinfo` holds the active per-basic-block string facts.
  - `decl_to_stridxlist_htab` maps declarations plus offsets to string-info indices.
  - `strlen_to_stridx` records `strlen`-derived values and source locations for later diagnostics.
  - `laststmt` keeps the last removable/adjustable nul-writing statement.
- Primary fact record:
  - `struct strinfo` stores `nonzero_chars`, `ptr`, `stmt`, `alloc`, `endptr`, chain links (`first`, `next`, `prev`), mutability flags, and `full_string_p`.
  - The chain fields represent related pointers into the same string so updates can be propagated lazily.
- Publicly relevant helpers defined here:
  - `get_range`
  - `set_strlen_range`
  - `get_range_strlen_dynamic`
  - `is_strlen_related_p`
  - `maybe_diag_stxncpy_trunc`
  - `use_in_zero_equality`
- Main pass class:
  - `class strlen_pass : public dom_walker`
  - Key methods include `check_and_optimize_stmt`, `check_and_optimize_call`, `handle_builtin_strlen`, `handle_builtin_memcpy`, `handle_builtin_strcat`, `handle_store`, `handle_assign`, `before_dom_children`, and `after_dom_children`.
- Pass registration:
  - `printf_strlen_execute(function *, bool warn_only)`
  - `pass_warn_printf` / `make_pass_warn_printf`
  - `pass_strlen` / `make_pass_strlen`

## Control Flow

- Pass setup and teardown:
  - `printf_strlen_execute()` initializes dominance info, loop/SCEV support, optional `strlen_to_stridx` warning tracking, SSA-to-string-index storage, and range infrastructure via `enable_ranger(fun)`.
  - It then runs `strlen_pass walker(...).walk(ENTRY_BLOCK_PTR_FOR_FN(fun))` and finally releases all temporary tables, pools, ranger state, SCEV state, and dominance data.
- Dominator-tree walk:
  - `before_dom_children()` inherits or invalidates the current `stridx_to_strinfo` state from the immediate dominator, propagates matching pointer PHI string indices, then scans each statement in block order.
  - For blocks with virtual PHIs, `do_invalidate()` walks intervening vdefs and either invalidates affected string facts selectively or drops all facts if the search budget is exceeded.
  - `after_dom_children()` frees the owned `strinfo` vector for the block.
- Per-statement dispatch:
  - `check_and_optimize_stmt()` separates calls, assignments, and equality conditions.
  - Calls are delegated through `check_and_optimize_call()`, which handles builtin families such as `strlen`, `strchr`, `strcpy`, `strncpy`/`stpncpy`, `memcpy`, `strcat`, allocators, `memset`, and string compares.
  - Non-call assignments either propagate pointer provenance, handle pointer arithmetic, fold integral character loads/stores, or update destination string facts.
- Representative builtin handling:
  - `handle_builtin_strlen()` tries to replace `strlen`/`strnlen` with constants or known expressions, updates range info on the result, and caches origin data in `strlen_to_stridx` for later diagnostics.
  - `handle_builtin_stxncpy_strncat()` reasons about source/destination lengths and recognizes bounds derived from `strlen`, issuing `-Wstringop-truncation` or `-Wstringop-overflow` diagnostics when appropriate.
  - `handle_builtin_memcpy()` transfers or refines destination `strinfo` when a copy length matches a known source string extent, preserving chain consistency and marking writes to avoid immediate invalidation.
  - `handle_builtin_strcat()` updates destination length, checks overlap/bounds, and can steer transformations toward copy-style operations when length facts are usable.
  - `handle_integral_assign()` folds loads of known terminating nuls to constant zero and installs nonzero ranges for earlier characters.
- Memory effects and invalidation:
  - After each statement, `maybe_invalidate(stmt, zero_write)` drops or preserves string facts depending on whether the statement writes memory, whether the write is all-zero, and whether specific `strinfo` entries were marked `dont_invalidate`.

## Dependencies

- GCC middle-end infrastructure:
  - GIMPLE/SSA core: `tree.h`, `gimple.h`, `ssa.h`, `tree-ssa.h`, `gimple-iterator.h`, `tree-cfg.h`, `tree-dfa.h`
  - pass and walk support: `tree-pass.h`, `domwalk.h`
  - alias/range infrastructure: `tree-ssa-alias.h`, `pointer-query.h`, `gimple-range.h`, `vr-values.h`
  - folding and lowering support: `gimple-fold.h`, `fold-const.h`, `gimplify.h`, `gimplify-me.h`
  - loop/range derivation: `cfgloop.h`, `tree-ssa-loop.h`, `tree-scalar-evolution.h`
  - diagnostics: `gimple-ssa-warn-access.h`, `gimple-ssa-warn-restrict.h`, `diagnostic-core.h`, `diagnostic.h`, `intl.h`
- It also depends on externally defined behavior:
  - `handle_printf_call` declared in the header and implemented in a different source file.

## Integration Points

- Registered as two GCC passes:
  - `warn-printf` runs only when not optimizing and only for format-overflow/truncation diagnostics.
  - `strlen` runs under optimization and combines diagnostics with transformations.
- Uses ranger and pointer-query infrastructure as the current source of range and alias information, so its precision depends on the broader SSA analysis pipeline.
- Feeds other passes through updated GIMPLE, installed range info (`set_range_info` and `set_strlen_range`), and CFG cleanup requests (`TODO_cleanup_cfg`).
- Shares data with warning logic through `strlen_to_stridx`, allowing later bounded-copy checks to point back to the originating `strlen` computation.
- Integrates with allocation/copy patterns by rewriting or removing statements, such as the `malloc` + zero-initialization to `calloc` conversion handled in `handle_assign`.

## Risks

- Correctness depends on subtle lifetime rules for `strinfo` chains. A stale `first`/`prev`/`next` relationship or missed `unshare_strinfo()` before mutation could propagate incorrect lengths across related pointers.
- The pass mixes optimization and diagnostics. Incorrect provenance tracking in `strlen_to_stridx` or `is_strlen_related_p()` could produce either missed warnings or false positives.
- Precision hinges on invalidation discipline. Overly aggressive invalidation loses optimization opportunities; missed invalidation risks unsound transformations after writes through aliases.
- Several transformations rely on exact statement shapes, such as recognizing `len = strlen(x) + 1` for `memcpy` or specific zero-initialization patterns for `calloc`; small upstream IR changes can silently disable intended optimizations.
- The dominator walk carries mutable per-block state in `bb->aux` and shared vectors, so ownership mistakes would create use-after-free or cross-block contamination bugs.

## Test/Build Signals

- Dump-based observability is built in:
  - many transformations print `Optimizing:` / `into:` traces under `TDF_DETAILS`
  - the `pointer_query` cache can be dumped at pass end
- Defensive checks include repeated `gcc_assert` use around invariants such as string-index ownership and recognized builtin families.
- Pass-gate signals:
  - `pass_warn_printf::gate()` requires `!optimize` and active format warnings.
  - `pass_strlen::gate()` requires optimization plus at least one relevant warning/optimization flag (`warn_format_overflow`, `warn_format_trunc`, `warn_restrict`, `flag_optimize_strlen`, or `flag_printf_return_value`).
- Build/runtime signals also include explicit CFG cleanup requests when folded statements invalidate EH edges, which makes regressions visible in later middle-end verification.
