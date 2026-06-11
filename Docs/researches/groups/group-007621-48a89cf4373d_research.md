## `sources/pkg-config/glib/glib/gsequence.c`
- Purpose: implements `GSequence`, a list-like container backed by a balanced binary tree/treap, with stable iterators and efficient sorted insert/search/reordering.
- Core data structures: `_GSequence` stores `end_node`, `data_destroy_notify`, `access_prohibited`, and `real_sequence`; `_GSequenceNode` stores subtree size `n_nodes`, tree links, and payload `data`. The end sentinel’s `data` points back to the owning sequence.
- Important public entry points: creation/destruction (`g_sequence_new`, `g_sequence_free`), traversal (`g_sequence_foreach[_range]`), positional access (`g_sequence_get_begin_iter`, `g_sequence_get_iter_at_pos`, `g_sequence_iter_move`), mutation (`append`, `prepend`, `insert_before`, `remove`, `move`, `move_range`, `swap`), and sorted operations (`sort`, `insert_sorted`, `search`, `lookup`, plus `_iter` variants).
- Internal mechanics: tree order is maintained with node rotations plus a pseudo-random heap priority derived from node addresses (`get_priority`), making this a treap. `n_nodes` supports rank/select operations via `node_get_pos` and `node_get_by_pos`.
- Integration role: this is the concrete implementation behind the API declared in `gsequence.h`. It depends on GLib allocation and diagnostics (`g_new`, `g_free`, `g_slice_new0`, `g_return_*`, `g_warning`, `g_assert`).
- Notable design detail: temporary sequences are created during sort/search/insert-sorted operations so iterator-based user comparators can safely call `g_sequence_iter_get_sequence()` and still see the “real” sequence via `real_sequence`.
- Safety/behavior guardrails: `access_prohibited` blocks re-entrant access during sort/search/foreach-sensitive regions; `check_seq_access()` warns instead of aborting. Iterator invalidation is narrowly scoped to removed elements.
- Risks: correctness depends on subtle sentinel handling (`is_end`, `node_find[_closest]` never exposing end node to user comparators), exact subtree count maintenance after rotations/cuts/joins, and address-derived priority assumptions. Comparator callbacks that mutate the same sequence are explicitly unsupported and can trigger warnings or undefined behavior.
- Study notes: trace `g_sequence_sort_iter()` and `g_sequence_move_range()` to understand the temporary-sequence pattern and the cut/join treap surgery. `node_find_closest()` is the key to “insertion point” semantics.

## `sources/pkg-config/glib/glib/gsequence.h`
- Purpose: public declaration surface for `GSequence` and iterator APIs.
- Key types: opaque `GSequence`; `GSequenceIter` is typedef’d to `_GSequenceNode`, exposing no fields publicly; `GSequenceIterCompareFunc` compares iterators rather than raw payloads.
- API coverage: lifecycle, traversal, positional iterator retrieval, sorted insertion/search/lookup, range operations, iterator movement/comparison, and value access/update.
- Versioning/ABI notes: symbols are annotated with `GLIB_AVAILABLE_IN_ALL` or `GLIB_AVAILABLE_IN_2_34`/`2.28`, indicating stable exported API/version gating.
- Header discipline: direct inclusion is blocked unless through `<glib.h>` or during GLib compilation.
- Integration role: consumers compile against this header while all tree details remain hidden in `gsequence.c`.
- Study notes: the split between data comparators and iterator comparators is important because Gtk/GLib users sometimes need compare callbacks that inspect sequence context, not only payloads.

## `sources/pkg-config/glib/glib/gshell.c`
- Purpose: implements shell-like quoting, unquoting, and argv parsing for a restricted `/bin/sh`-style syntax subset.
- Important symbols: `g_shell_error_quark`, `GShellError` domain use, `g_shell_quote`, `g_shell_unquote`, `g_shell_parse_argv`, plus internal `unquote_string_inplace()` and `tokenize_command_line()`.
- Parsing model: tokenization handles blanks, newlines, comments beginning with `#` at token start, single quotes, double quotes, and backslash escapes. It explicitly does not implement shell expansions such as variables, globs, tilde expansion, redirections, or operators.
- Quote semantics: single quotes are literal-only; double quotes allow backslash escaping of `"`, `\`, `` ` ``, `$`, and newline. Outside quotes, backslash escapes the following character and removes escaped newlines.
- Dependencies: `GSList` is used as a temporary token list; `GString` builds transformed strings; `glibintl.h` provides translated error messages.
- Integration role: this is a utility layer used by higher-level process spawning code such as `g_spawn_command_line_*()` in `gspawn-win32.c`, converting a single command line into `argv`.
- Risks: behavior intentionally diverges from a real shell for unsupported features, so callers must not expect shell expansion. Comment detection is position-sensitive and fairly literal. The tokenizer/unquoter split is subtle: tokenization preserves quotes for later removal.
- Study notes: read `tokenize_command_line()` together with the long UNIX98 commentary block; that block explains the intended compliance boundary better than the function signatures alone.

## `sources/pkg-config/glib/glib/gshell.h`
- Purpose: public API header for shell-style quoting and argv parsing helpers.
- Key declarations: `G_SHELL_ERROR` quark macro, `GShellError` enum, `g_shell_quote`, `g_shell_unquote`, `g_shell_parse_argv`.
- ABI/version notes: all declared entry points are marked `GLIB_AVAILABLE_IN_ALL`, indicating broad compatibility.
- Dependency surface: only requires `glib/gerror.h`, since the interface is mostly `gchar*`, `gboolean`, and `GError`.
- Integration role: lightweight front door used by code needing command line parsing without launching a shell.
- Study notes: the enum has a generic `G_SHELL_ERROR_FAILED` even though current implementation mostly uses `BAD_QUOTING` and `EMPTY_STRING`.

## `sources/pkg-config/glib/glib/gslice.c`
- Purpose: implements GLib’s slice allocator, optimized for frequent allocation/free of small fixed-size blocks with thread-local magazines, global magazine cache, slab allocator, and system allocator fallback.
- Configuration/state: global `slice_config`, singleton `allocator`, thread-local `private_thread_memory`, and `sys_page_size`. Runtime knobs include `G_SLICE` env parsing and deprecated config APIs like `g_slice_set_config()`.
- Layered allocator design: `allocator_categorize()` selects among magazine cache, direct slab allocator, or plain `malloc`. Small aligned sizes usually use per-thread magazines; larger eligible sizes use slabs; oversized or forced cases use `g_malloc/g_free`.
- Important internals: `ThreadMemory` holds two magazines per chunk-size class; `Allocator` owns contention counters, cache rings, slab rings, and page-size bounds; `SlabInfo` tracks per-slab free list and allocation count.
- Concurrency/scalability: fast path is thread-local with `GPrivate`; magazine cache and slab structures are protected by separate mutexes. `g_mutex_lock_a()` adapts contention counters to resize magazine thresholds dynamically.
- Memory debugging: `debug_blocks` mode tracks allocations in a custom hash/tree-like structure (`smc_tree_*`) and validates size on free; `RUNNING_ON_VALGRIND` disables slice optimization unless overridden by `G_SLICE`.
- Platform allocation backend: prefers `posix_memalign`, then `memalign`, then `valloc`, else a fallback page allocator using `GTrashStack`. Alignment and page-size math are central to slab layout.
- Integration role: this allocator underpins other GLib containers here, notably `GSequenceNode` and `GSList` nodes, via `g_slice_new*`/`g_slice_free*`.
- Risks: highly stateful and concurrency-sensitive code; correctness depends on aligned size calculations (`P2ALIGN`, `SLAB_INDEX`), ring maintenance, and correct size-matched frees from callers. The config setter has a visible missing `break` after `G_SLICE_CONFIG_COLOR_INCREMENT`, causing fallthrough to `default`, though with no extra side effect beyond style/signal.
- Study notes: start with `g_slice_alloc`/`g_slice_free1`, then trace into magazine reload/unload and finally slab allocation/free. The large block comment accurately maps the implementation layers.

## `sources/pkg-config/glib/glib/gslice.h`
- Purpose: public slice allocator API and convenience macros.
- Core API: `g_slice_alloc`, `g_slice_alloc0`, `g_slice_copy`, `g_slice_free1`, `g_slice_free_chain_with_offset`.
- Important macros: `g_slice_new`, `g_slice_new0`, `g_slice_dup`, `g_slice_free`, `g_slice_free_chain`. They encode type-safe size calculation and in some cases compile-time pointer-type checking tricks.
- Debug/config surface: deprecated `GSliceConfig` enum and getters/setters remain declared; `g_slice_debug_tree_statistics()` is available only under `G_ENABLE_DEBUG`.
- ABI/header discipline: guarded for inclusion via `<glib.h>` and annotated with allocation attributes like `G_GNUC_ALLOC_SIZE`.
- Integration role: many GLib containers use this header to allocate fixed-size nodes without depending on allocator internals.
- Study notes: the macros are part of the ergonomics story; the actual allocator contract still requires size consistency between alloc and free.

## `sources/pkg-config/glib/glib/gslist.c`
- Purpose: implements the classic singly linked list container `GSList`.
- Allocation strategy: node allocation/free is routed through the slice allocator via `_g_slist_alloc[_0]` and `_g_slist_free1`, making `GSList` a direct consumer of `gslice`.
- Main operations: append/prepend/insert/insert_before/concat, remove/remove_all/remove_link/delete_link, shallow and deep copy, reverse, nth/index/find helpers, foreach, and sorted insert/sort.
- Algorithm choices: append/last/length/position/index/nth are linear scans; sorting is a stable merge sort (`g_slist_sort_real` + `g_slist_sort_merge`), appropriate for linked lists.
- Ownership behavior: `g_slist_free()` only frees nodes; `g_slist_free_full()` first applies a destroy callback to each `data`. Copy is shallow unless `g_slist_copy_deep()` is used.
- Integration role: generic list utility reused elsewhere in this subset, notably by `gshell.c` for token lists and `gspawn-win32-helper.c` for fd-closure tracking.
- Risks: removal/search compare raw pointer equality unless using `find_custom` or sorted APIs. Frequent arbitrary deletions are O(n), which the docs explicitly warn about.
- Study notes: `g_slist_insert_sorted_real()` and merge-sort helpers show the expected GLib pattern of taking `GFunc` and casting to `GCompareDataFunc` for shared internal implementations.

## `sources/pkg-config/glib/glib/gslist.h`
- Purpose: public declaration header for the singly linked list API.
- Exposed structure: unlike `GSequence`, `GSList` is not opaque; fields `data` and `next` are public, enabling stack-allocated or manually traversed usage.
- API surface: full CRUD, concatenation, reversal, shallow/deep copy, lookup helpers, length/index, foreach, and sorted operations.
- Convenience macro: `g_slist_next()` safely returns `next` or `NULL`.
- Dependencies: includes `gmem.h` and `gnode.h` for base GLib types and callback typedefs.
- ABI/version notes: most functions are `GLIB_AVAILABLE_IN_ALL`; `g_slist_copy_deep` is gated at `2.34`.
- Study notes: because the struct is public, ABI stability here is about field layout as much as symbol stability.

## `sources/pkg-config/glib/glib/gspawn-win32-helper.c`
- Purpose: helper executable used on Windows to perform process-launch steps that the main GLib process cannot do safely/reliably itself, such as changing directory, redirecting stdio, and closing inherited CRT file descriptors before spawning the real child.
- Build/entry-point behavior: compiled as a GUI app by default (`WinMain`) to avoid flashing a console window; can use `main` if `HELPER_CONSOLE` is defined.
- Shared contract: includes `gspawn-win32.c` with `GSPAWN_HELPER` defined to reuse constants like `ARG_*`, `CHILD_*`, and `dup_noninherited()`.
- Important routines: `write_err_and_exit()` reports structured failure back to the parent over a pipe; `protect_wargv()` applies Windows CRT quoting rules for wide-character argv reconstruction; the main body interprets helper arguments, performs `dup2`, `_wchdir`, fd closing, then `_wspawnv[p]`.
- Windows-specific quirks: optional invalid parameter handler for newer MSVC runtimes suppresses hard aborts on bad descriptors during `_get_osfhandle`; it uses `__wgetmainargs()` to obtain wide-character argv/env.
- Integration role: orchestrated by `gspawn-win32.c` when direct `_spawn*` is insufficient, then reports either an error code/errno pair or the spawned child handle back to the parent.
- Risks: hard-coded fd close scan `for (i = 3; i < 1000; i++)` is heuristic; correctness depends on exact parent/helper argument protocol and HANDLE duplication timing via the sync pipe.
- Study notes: compare this file with `do_spawn_with_pipes()` in `gspawn-win32.c`; they are two halves of the same spawn protocol.

## `sources/pkg-config/glib/glib/gspawn-win32.c`
- Purpose: Windows-specific implementation of GLib process spawning APIs, including async/sync spawn, pipe handling, command-line wrappers, and compatibility shims for older non-UTF-8 callers.
- Key exported functionality: `g_spawn_async_utf8`, `g_spawn_sync_utf8`, `g_spawn_async_with_pipes_utf8`, command-line wrappers, `g_spawn_close_pid`, `g_spawn_check_exit_status`, plus non-UTF-8 compatibility wrappers for 32-bit builds.
- Central design constraint: Win32 lacks `fork()` and robust per-process current-directory / non-inherited-fd control in CRT space, so many cases require launching `gspawn-win32-helper(.exe)` to prepare the child environment.
- Important internals: `protect_argv[_string]()` implements Windows CRT quoting rules; `do_spawn_directly()` uses `_wspawn*` when helper is unnecessary; `do_spawn_with_pipes()` builds helper argv, sets up pipes, reads structured helper reports, and duplicates returned child handles when needed.
- Encoding strategy: UTF-8 APIs convert argv/env/working-directory into UTF-16 before `_wspawn*`. Older API entry points convert locale strings to UTF-8, then delegate into the UTF-8 core.
- Pipe/report protocol: helper and parent communicate over dedicated pipes for child error reporting and synchronization; sync spawn may defer reading helper status until the grandchild exits.
- Dependencies: uses `g_shell_parse_argv()` for command-line wrappers, `GIOChannel` polling for sync output capture, `glib-private` helper lookup, Windows CRT/process APIs, and GLib error/quark machinery.
- Risks: Windows quoting semantics are notoriously non-shell-like, so correctness depends on the custom quoting functions matching CRT parsing. There is a lot of cleanup/error-path complexity around handle inheritance, pipe EOF behavior, and helper lifecycle.
- Study notes: read `do_spawn_with_pipes()` first; it is the control center. Then map how `gspawn-win32-helper.c` consumes the constructed argument protocol.
