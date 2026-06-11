## `sources/binutils-gdb/gdbsupport/next-iterator.h`
Purpose: tiny forward iterator adapter for intrusive singly linked lists where nodes expose a `next` field.

Key symbols: `next_iterator<T>` stores `T *m_item`, dereferences to `T*`, advances with `m_item = m_item->next`; `next_range<T>` aliases `iterator_range<next_iterator<T>>`.

Dependencies/integration: depends on `gdbsupport/iterator-range.h`; intended for legacy GDB list types rather than STL containers.

Risks/study notes: `operator++` assumes non-null `m_item`; the node contract is purely structural (`T` must have `next`), so misuse fails at compile time or crashes at runtime.

## `sources/binutils-gdb/gdbsupport/observable.h`
Purpose: generic observer/observable utility with optional dependency ordering between observers.

Key symbols: `gdb::observers::token` gives address-identity detach/dependency keys; `observable<T...>` stores `std::function<void(T...)>` callbacks plus `name` and dependency token list; `notify`, `attach`, `detach`, `sort_observers`, `visit_for_sorting`.

Dependencies/integration: uses `std::vector`, `std::function`, `std::remove_if`, `std::find_if`; debug hooks depend on `observer_debug`, `debug_prefixed_printf_cond`, `scoped_debug_start_end`, and `gdb_assert`.

Risks/study notes: explicitly non-reentrant during notification; dependency sort is DFS topological sort and asserts on cycles; `detach` logs `iter->name` after `remove_if`, which assumes at least one matching observer and is unsafe if no token match exists.

## `sources/binutils-gdb/gdbsupport/offset-type.h`
Purpose: macro-based strong typedef system for offset-like integers with pointer-like arithmetic semantics.

Key symbols: `DEFINE_OFFSET_TYPE(TYPE, UNDERLYING)` creates `enum class` plus ADL marker `is_offset_type`; `DEFINE_OFFSET_ARITHM_OP` generates `+`, `-`, `+=`, `-=` with underlying integers; `operator+(E,E)=delete`; `operator-(E,E)` returns underlying delta.

Dependencies/integration: relies on `std::underlying_type`, `std::declval`, SFINAE via `is_offset_type` lookup.

Risks/study notes: safety comes from no implicit conversion and deleted offset+offset; all functionality is macro/ADL driven, so missing `DEFINE_OFFSET_TYPE` means operators silently do not participate.

## `sources/binutils-gdb/gdbsupport/osabi.cc`
Purpose: runtime mapping between `gdb_osabi` enum values, human-readable names, and target-triplet regex strings.

Key symbols: `gdb_osabi_names[]` is generated from `osabi.def`; `gdbarch_osabi_name`, `osabi_from_tdesc_string`, `osabi_triplet_regexp`.

Dependencies/integration: depends on `gdbsupport/osabi.h`, `ARRAY_SIZE`, and `streq`; index order must match enum order exactly.

Risks/study notes: invalid enum values fall back to the `<invalid>` entry; ABI compatibility depends on keeping emitted strings stable, especially for gdbserver/tdesc interchange.

## `sources/binutils-gdb/gdbsupport/osabi.def`
Purpose: single source of truth for known OS ABI names and optional target-triplet regexes via X-macro expansion.

Key symbols: `GDB_OSABI_DEF_FIRST`, repeated `GDB_OSABI_DEF`, `GDB_OSABI_DEF_LAST`; entries like `LINUX`, `DARWIN`, `WINDOWS`, `INVALID`.

Dependencies/integration: consumed by both `osabi.h` and `osabi.cc`; comments note emitted names cannot change because gdbserver transmits them.

Risks/study notes: ordering is semantically significant because enum values and table indices are coupled.

## `sources/binutils-gdb/gdbsupport/osabi.h`
Purpose: public declaration of the `gdb_osabi` enum and name/lookup helpers.

Key symbols: enum `gdb_osabi` generated from `osabi.def`; declarations for `osabi_from_tdesc_string`, `gdbarch_osabi_name`, `osabi_triplet_regexp`.

Dependencies/integration: shared by GDB and gdbserver target-description handling.

Risks/study notes: header comment warns enum edits must stay in sync with `osabi.cc`’s lookup table.

## `sources/binutils-gdb/gdbsupport/owning_intrusive_list.h`
Purpose: owning wrapper around `intrusive_list` that manages element lifetime with `std::unique_ptr`.

Key symbols: `owning_intrusive_list<T, AsNode>` privately inherits `intrusive_list`; ownership-taking `push_front/back`, `insert`, `emplace*`, destroying `pop_*`, `erase`, `clear`, and ownership-releasing `release_ret release(const_iterator)`.

Dependencies/integration: depends on `intrusive_list.h`; assumes intrusive nodes are embedded in `T` and unlinking is available via base API.

Risks/study notes: ownership transfers via `elem.release()`; any element inserted must have been heap-allocated compatibly with `delete`; `splice` preserves ownership semantics across lists.

## `sources/binutils-gdb/gdbsupport/packed.h`
Purpose: byte-aligned packed scalar wrapper, mainly as a safer alternative to bit-fields when separate memory locations are required, including atomic usage.

Key symbols: `packed<T, Bytes>` with two storage strategies (`gdb_byte[Bytes]` or packed bit-field `m_val`), implicit `operator T()`, constructor from `T`; `PACKED_ATOMIC_OP` generates comparison operators between `std::atomic<packed<...>>`, `packed`, and raw `T`.

Dependencies/integration: depends on `traits.h`, `<atomic>`, `ULONGEST`, `gdb_byte`, `HOST_CHAR_BIT`, `ATTRIBUTE_PACKED`; platform switches for Windows/Clang and `__gcc_struct__`.

Risks/study notes: truncation is possible when `Bytes < sizeof(T)`; array implementation is portability fallback; static assertions enforce size/alignment and trivial-copy requirements so `std::atomic<packed<...>>` can work.

## `sources/binutils-gdb/gdbsupport/parallel-for.h`
Purpose: synchronous and asynchronous parallel-for helpers built on GDB’s global thread pool and work queues.

Key symbols: `parallel_for_each<batch_size>`, `sequential_for_each`, async shared state `detail::pfea_state`, and `parallel_for_each_async<min_batch_size>`.

Dependencies/integration: depends on `iterator-range.h`, `thread-pool.h`, `work-queue.h`, `std::tuple`, `std::make_from_tuple`; worker objects are per-thread and invoked on batches.

Risks/study notes: requires random-access iterators (`last - first`, range indexing in debug output); async version decays worker constructor args to avoid dangling references, so callers must use pointers/reference_wrappers for shared state; done callback runs in whichever worker releases the last shared state reference.

## `sources/binutils-gdb/gdbsupport/pathstuff.cc`
Purpose: concrete path/canonicalization helpers, environment-based standard directories, shell/temp naming, and parent/child path checks.

Key symbols: global `current_directory`; `gdb_realpath`, `gdb_realpath_keepfile`, `gdb_abspath`, `child_path`, `path_join`, `contains_dir_separator`, `get_standard_cache_dir`, `get_standard_temp_dir`, `get_standard_config_dir`, `get_standard_config_filename`, `find_gdb_home_config_file`, `get_shell`, `make_temp_filename`.

Dependencies/integration: depends on `pathstuff.h`, host/path macros from `host-defs.h` and `filenames.h`, tilde expansion, `stat`, environment variables, Windows `GetFullPathName`.

Risks/study notes: Windows path canonicalization intentionally preserves case and normalizes duplicated backslashes even for nonexistent files; `child_path` is separator-sensitive; directory helpers return empty string when no suitable env vars exist, except temp-dir lookup may throw via `error`.

## `sources/binutils-gdb/gdbsupport/pathstuff.h`
Purpose: public API for path utilities and standard directory discovery.

Key symbols: declarations matching `pathstuff.cc`, overloads of `gdb_abspath`, variadic `path_join`, `current_directory`.

Dependencies/integration: uses `byte-vector.h`, `array-view.h`, POSIX headers, and path macros from other GDB headers.

Risks/study notes: `gdb_abspath` uses `current_directory`, not necessarily process CWD; `path_join` statically requires at least two components; config-file helper intentionally strips a leading dot when mapping into XDG-style config directories.

## `sources/binutils-gdb/gdbsupport/poison.h`
Purpose: compile-time poisoning of unsafe C memory/allocation APIs when used with non-trivial C++ types.

Key symbols: traits `IsMemsettable`, `IsRelocatable`, `IsMallocable`, `IsFreeable`; deleted overloads for `memset`, `memcpy`, `memmove`, `free`; wrapper templates/macros redefining `XNEW`, `XCNEW`, `XDELETE`, vector/variable/obstack variants.

Dependencies/integration: depends on `traits.h`, `obstack.h`, and preexisting `X*` allocation macros.

Risks/study notes: inclusion order matters because macros are redefined here; goal is guardrail, not runtime behavior; “mallocable” is stricter than ordinary heap-allocatable because it assumes trivial construction/destruction semantics.

## `sources/binutils-gdb/gdbsupport/preprocessor.h`
Purpose: small utility macros for token concatenation, stringification, and escaping parenthesized macro arguments.

Key symbols: `CONCAT`, `STRINGIFY`, `ESC_PARENS`.

Dependencies/integration: standalone helper header reused by other macro-heavy utilities like `scope-exit.h`.

Risks/study notes: standard two-level macro expansion pattern is used so macro arguments expand before concatenation/stringification.

## `sources/binutils-gdb/gdbsupport/print-utils.cc`
Purpose: thread-local circular-buffer formatting helpers for integers, addresses, and radix conversions.

Key symbols: `get_print_cell`, private `decimal2str`, `octal2str`; public `pulongest`, `plongest`, `phex_ulongest`, `phex_nz_ulongest`, `hex_string`, `hex_string_custom`, `int_string`, `core_addr_to_string`, `core_addr_to_string_nz`, `host_address_to_string_1`.

Dependencies/integration: depends on `print-utils.h`, `xsnprintf`, `internal_error`, translation macro `_`, and types like `ULONGEST`, `LONGEST`, `CORE_ADDR`.

Risks/study notes: results are only stable until later formatting calls in the same thread; implementation is width-sensitive and manually chunks decimal/octal to avoid library-format limitations; `hex_string_custom` asserts buffer capacity.

## `sources/binutils-gdb/gdbsupport/print-utils.h`
Purpose: declarations/templates for the cell-based formatting helpers.

Key symbols: `PRINT_CELL_SIZE`, templates `phex<T>` and `phex_nz<T>`, plus declarations for decimal/hex/address/string helpers and `get_print_cell`.

Dependencies/integration: callers rely on thread-local shared buffers rather than returned owning strings.

Risks/study notes: API is intentionally lightweight but non-owning; repeated calls in one expression can overwrite prior results.

## `sources/binutils-gdb/gdbsupport/ptid.cc`
Purpose: defines canonical global `ptid_t` constants and string formatting.

Key symbols: `null_ptid`, `minus_one_ptid`, `ptid_t::to_string()` returning `"pid.lwp.tid"`.

Dependencies/integration: depends on `ptid.h`, `print-utils.h`, and `string_printf`.

Risks/study notes: `tid` is formatted with `pulongest`, so it uses print-cell temporary storage inside a returned owning `std::string`.

## `sources/binutils-gdb/gdbsupport/ptid.h`
Purpose: POD-like value type representing process/thread identity across GDB layers.

Key symbols: `ptid_t` fields `m_pid`, `m_lwp`, `m_tid`; predicates/accessors `pid`, `lwp_p`, `tid_p`, `is_pid`; matching logic `matches`; factories `make_null`, `make_minus_one`; `std::hash<ptid_t>` specialization; extern constants `null_ptid`, `minus_one_ptid`.

Dependencies/integration: used for inferior/thread identification across process/thread strata; depends on `common-types.h`.

Risks/study notes: semantics distinguish “whole process” `(pid,0,0)` from wildcard `(-1,0,0)`; hash is simple additive mixing, adequate but not robust against collisions.

## `sources/binutils-gdb/gdbsupport/ptrace.m4`
Purpose: autoconf probe for `ptrace` return type and argument signature across host variants.

Key symbols: macro `GDB_AC_PTRACE`; cached results `gdb_cv_func_ptrace_ret` and `gdb_cv_func_ptrace_args`; emitted defines `PTRACE_TYPE_RET`, `PTRACE_TYPE_ARG1/3/4[/5]`.

Dependencies/integration: uses `AC_CHECK_HEADERS`, `AC_COMPILE_IFELSE`, `AC_DEFINE_UNQUOTED`; handles GNU/Linux varargs form explicitly before trying fixed signatures.

Risks/study notes: this is ABI/tooling relevant because GDB must match native `ptrace` declarations exactly; defaults are intentionally conservative if probing fails.

## `sources/binutils-gdb/gdbsupport/range-chain.h`
Purpose: adapter that flattens a vector of ranges into one iterable range.

Key symbols: template `range_chain<Range>` and nested `iterator` with `m_ranges`, `m_index`, `std::optional<typename Range::iterator> m_current`, `skip_empty`.

Dependencies/integration: expects `Range` to expose `begin/end` and its iterator to expose `value_type`.

Risks/study notes: stores ranges by value, so copying a `range_chain` copies the sub-range container; dereference returns `Range::iterator::value_type` by value, matching underlying iterator semantics rather than forcing references.

## `sources/binutils-gdb/gdbsupport/refcounted-object.h`
Purpose: intrusive refcount base class plus policies for `gdb::ref_ptr`.

Key symbols: `refcounted_object` with `incref`, `decref`, `refcount`; policy structs `refcounted_object_ref_policy` and `refcounted_object_delete_ref_policy<T>`.

Dependencies/integration: intended for use with an external smart pointer type that calls these policy hooks.

Risks/study notes: refcount is plain `int`, not atomic; thread safety must be external. Delete policy assumes object lifetime should end exactly at zero.

## `sources/binutils-gdb/gdbsupport/reference-to-pointer-iterator.h`
Purpose: wraps reference-yielding iterators so callers can iterate over pointers instead.

Key symbols: `reference_to_pointer_iterator<IteratorType>`, `operator*` returning `&*m_it`, copy/move boilerplate, increment/decrement forwarding.

Dependencies/integration: bridges intrusive-list/reference-style iterators to older GDB code that expects pointer iteration.

Risks/study notes: assumes dereferencing underlying iterator yields an lvalue object with stable address; post-increment/decrement return `self_type&`, not the usual value snapshot, so it behaves non-idiomatically but likely suffices for internal loops.

## `sources/binutils-gdb/gdbsupport/remote-args.cc`
Purpose: implements splitting of inferior argument strings into argv-like vectors for remote protocol use.

Key symbols: `gdb::remote_args::split`, which uses `gdb_argv` and copies elements into `std::vector<std::string>`.

Dependencies/integration: depends on `remote-args.h`, `common-inferior.h`, and `buildargv.h`; this is one half of the GDB↔gdbserver argument transport story.

Risks/study notes: behavior is delegated to `gdb_argv`, so quoting/escaping semantics follow existing argv parsing logic rather than custom code here.

## `sources/binutils-gdb/gdbsupport/remote-args.h`
Purpose: declarations and inline join helper for converting between single-string inferior args and split argument vectors.

Key symbols: namespace `gdb::remote_args`, `split`, and template `join` forwarding to `construct_inferior_arguments(..., true)`.

Dependencies/integration: relies on `common-inferior.h` for `construct_inferior_arguments` and `array_view`; intended for interoperability with gdbserver’s string/vector requirements.

Risks/study notes: round-trip is semantic, not lexical; comments explicitly note `split` followed by `join` may normalize quoting into escapes.

## `sources/binutils-gdb/gdbsupport/rsp-low.cc`
Purpose: low-level Remote Serial Protocol encoding/decoding helpers for hex and escaped binary payloads.

Key symbols: `tohex`, `pack_nibble`, `pack_hex_byte`, `unpack_varlen_hex`, `hex2str`, overloaded `bin2hex`, `remote_escape_output`, `remote_unescape_input`; internal `ishex`, `needs_escaping`, `hexchars`.

Dependencies/integration: depends on `rsp-low.h`, `fromhex`, `gdb_byte`, `array_view`, and `error`.

Risks/study notes: escaping covers `'$'`, `'#'`, `'}'`, and `'*'`, which matters for both client and server packet correctness; `remote_unescape_input` errors on unmatched trailing escape or output overflow.

## `sources/binutils-gdb/gdbsupport/rsp-low.h`
Purpose: declarations for low-level RSP helpers.

Key symbols: hex packing/unpacking APIs, string/buffer `bin2hex`, and binary escape/unescape functions.

Dependencies/integration: used by remote protocol code on both GDB and gdbserver sides.

Risks/study notes: `remote_escape_output` is unit-aware (`len_units`, `unit_size`) and may stop before consuming all input if output space cannot fit a whole unit.

## `sources/binutils-gdb/gdbsupport/run-time-clock.cc`
Purpose: implements chrono-style CPU runtime clocks for combined, user, and system time.

Key symbols: `run_time_clock::now`, helper `timeval_to_microseconds`, `get_run_time_thread_scope_available`, `get_run_time(user, system, scope)`.

Dependencies/integration: uses `getrusage` when available, otherwise falls back to `get_run_time()` from elsewhere; thread/process scope selected via `RUSAGE_THREAD` or `RUSAGE_SELF`.

Risks/study notes: if thread-scope accounting is unavailable, requested thread scope silently degrades to process scope; no error handling around `getrusage` is shown.

## `sources/binutils-gdb/gdbsupport/run-time-clock.h`
Purpose: chrono-compatible clock type declarations for user CPU, system CPU, and combined runtime.

Key symbols: `user_cpu_time_clock`, `system_cpu_time_clock`, `run_time_clock`, enum `run_time_scope`, `get_run_time`, `get_run_time_thread_scope_available`.

Dependencies/integration: designed for code that wants `std::chrono` interfaces without exposing platform timing APIs directly.

Risks/study notes: `user_cpu_time_clock::now` and `system_cpu_time_clock::now` are intentionally deleted to force paired retrieval via `get_run_time`.

## `sources/binutils-gdb/gdbsupport/safe-iterator.h`
Purpose: iterator/range wrapper that remains incrementable after deleting the current element.

Key symbols: `basic_safe_iterator<Iterator>` stores current, next, and end iterators; `basic_safe_range<Range>` returns these iterators.

Dependencies/integration: intended for intrusive or container iteration patterns where `delete *it` would otherwise invalidate `it`.

Risks/study notes: safety only covers deleting the current element because `m_next` is prefetched; it does not protect against arbitrary container mutation that invalidates both iterators.

## `sources/binutils-gdb/gdbsupport/safe-strerror.cc`
Purpose: thread-safe `strerror` wrapper that handles GNU and XSI `strerror_r` variants.

Key symbols: overloaded `select_strerror_r` for `int` and `char*` returns; `safe_strerror(int errnum)` with `thread_local char buf[1024]`.

Dependencies/integration: used from common utility code, including IPA where gnulib is unavailable.

Risks/study notes: fallback string for undocumented errno values is synthesized locally; thread-local storage avoids global races.

## `sources/binutils-gdb/gdbsupport/scope-exit.h`
Purpose: generic RAII scope guard with optional cancellation and a macro shorthand.

Key symbols: `scope_exit_base<POLICY>`, `detail::scope_exit_policy<EF>`, `make_scope_exit`, `SCOPE_EXIT`, helper `scope_exit_lhs` and `operator+`.

Dependencies/integration: uses `preprocessor.h` for unique variable names and `traits`-style SFINAE via `gdb::Requires`.

Risks/study notes: policy constructor calls `f()` if storing the exit function throws, matching proposal semantics; `SCOPE_EXIT` captures by reference, so later mutation of locals affects cleanup behavior.

## `sources/binutils-gdb/gdbsupport/scoped_fd.h`
Purpose: RAII wrapper for raw file descriptors.

Key symbols: `scoped_fd` with move support, destructor close, `release`, `to_file`, `get`.

Dependencies/integration: depends on `<unistd.h>` and `gdb_file.h`; `to_file` bridges fd ownership into `FILE*`-backed `gdb_file_up`.

Risks/study notes: move assignment checks `m_fd != other.m_fd`, which is enough for self-move-ish cases but unusual; `to_file` only releases on successful `fdopen`.

## `sources/binutils-gdb/gdbsupport/scoped_ignore_signal.h`
Purpose: RAII signal blocker/ignorer for a specific signal, optionally consuming a pending instance on scope exit.

Key symbols: template `scoped_ignore_signal<Sig, ConsumePending>`, `scoped_ignore_signal_nop`, alias `scoped_ignore_sigpipe`.

Dependencies/integration: prefers per-thread blocking with `sigprocmask`; falls back to process-wide `signal(SIG_IGN)` where unavailable.

Risks/study notes: semantics differ sharply between block-mask and disposition fallback; `ConsumePending` exists to handle signals like `SIGPIPE` correctly without unintentionally eating process-wide signals like `SIGTTOU`.

## `sources/binutils-gdb/gdbsupport/scoped_ignore_sigttou.h`
Purpose: specialized RAII helper for ignoring `SIGTTOU` only when job control is active.

Key symbols: private `lazy_init<T>` union-based manual lifetime helper; `scoped_ignore_sigttou` conditionally constructs `scoped_ignore_signal<SIGTTOU, false>` based on global `job_control`.

Dependencies/integration: depends on `scoped_ignore_signal.h` and `job-control.h`.

Risks/study notes: custom lazy storage avoids optional overhead but requires careful manual ctor/dtor calls; behavior is intentionally conditional to avoid globally suppressing terminal stop semantics when job control is off.

## `sources/binutils-gdb/gdbsupport/scoped_mmap.cc`
Purpose: file-to-mmap convenience helper with error reporting.

Key symbols: `mmap_file(const char *filename)` opens file, computes size with `lseek`, rejects empty files, returns `scoped_mmap`.

Dependencies/integration: only built under `HAVE_SYS_MMAN_H`; depends on `scoped_fd`, `gdb_open_cloexec`, and GDB error helpers.

Risks/study notes: uses `lseek` to determine size, so it assumes seekable files; empty files are treated as errors because they cannot be mapped.

## `sources/binutils-gdb/gdbsupport/scoped_mmap.h`
Purpose: RAII wrapper around `mmap`/`munmap`.

Key symbols: `scoped_mmap` constructors, destructor, move ctor, `release`, `reset`, `size`, `get`; declaration of `mmap_file`.

Dependencies/integration: guarded by `HAVE_SYS_MMAN_H`; wraps raw mapping lifetime for callers that need file-backed memory views.

Risks/study notes: no move assignment operator; `release` transfers responsibility to caller, who must later `munmap`.

## `sources/binutils-gdb/gdbsupport/scoped_restore.h`
Purpose: simple save/restore RAII for variable values with optional immediate reassignment.

Key symbols: `scoped_restore_base`, alias `scoped_restore`, template `scoped_restore_tmpl<T>`, factories `make_scoped_restore`.

Dependencies/integration: used to temporarily override globals/locals and restore on scope exit.

Risks/study notes: copy construction transfers restore responsibility by nulling the source, so it behaves like move-by-copy; no general assignment operator is defined.

## `sources/binutils-gdb/gdbsupport/scoped_signal_handler.h`
Purpose: RAII installer for temporary signal handlers.

Key symbols: template `scoped_signal_handler<SIG>` storing previous disposition via `sigaction` or `signal`.

Dependencies/integration: prefers `sigaction` per platform guidance; uses `gdb_assert` when falling back to `signal`.

Risks/study notes: restores previous handler on destruction, but does not expose mask/flags customization; scope-based signal mutation can still be process-global and racy in multithreaded contexts.

## `sources/binutils-gdb/gdbsupport/search.cc`
Purpose: simple host-side target memory search over a callback-based memory reader.

Key symbols: `simple_search_memory`, `SEARCH_CHUNK_SIZE`, overlap buffer sized as `chunk + pattern_len - 1`, `memmem` search, warning/error returns `1` found / `0` not found / `-1` read failure.

Dependencies/integration: depends on `search.h`, `byte-vector.h`, formatting helpers like `pulongest` and `hex_string`.

Risks/study notes: overlap copy preserves matches spanning chunk boundaries; search aborts on first unreadable chunk instead of skipping gaps; `pattern_len` must be nonzero for the loop logic to make sense, but that is not asserted here.

## `sources/binutils-gdb/gdbsupport/search.h`
Purpose: declarations for callback-based memory search utility.

Key symbols: `SEARCH_CHUNK_SIZE`, callback typedef `target_read_memory_ftype`, declaration of `simple_search_memory`.

Dependencies/integration: depends on `function-view.h`; shared by normal code and unit tests.

Risks/study notes: callback returns `bool` rather than errno/status detail, so callers only distinguish success vs halt-on-failure.

## `sources/binutils-gdb/gdbsupport/selftest.cc`
Purpose: runtime registry and executor for GDB self-tests.

Key symbols: static `selftests_registry tests`, `lazy_generators`; `register_test`, `add_lazy_generator`, `run_verbose`, `run_tests`, `all_selftests`.

Dependencies/integration: depends on `common-exceptions.h`, `common-debug.h`, `selftest.h`; tests are ordered by `std::set` name ordering and reset state via external `reset()` after each run.

Risks/study notes: duplicate registration is fatal via `gdb_assert_not_reached`; lazy generators are executed once and then cleared, so registration timing matters.

## `sources/binutils-gdb/gdbsupport/selftest.h`
Purpose: public self-test data structures, registration API, and assertion macro.

Key symbols: `selftests::selftest`, `selftests_registry`, `selftests_range`, `all_selftests`, `register_test`, `add_lazy_generator`, `run_tests`, `reset`, `SELF_CHECK`.

Dependencies/integration: uses `array-view`, `function-view`, `iterator-range`, `std::set`, `std::vector`.

Risks/study notes: `SELF_CHECK` throws via `error(...)`; tests are name-addressable and filterable by substring, not exact match.

## `sources/binutils-gdb/gdbsupport/selftest.m4`
Purpose: autoconf option handling for enabling compiled-in self/unit tests.

Key symbols: macro `GDB_AC_SELFTEST(ACTION-IF-ENABLED)`, `--enable-unit-tests`, `GDB_SELF_TEST`.

Dependencies/integration: default follows `$development` set by `GDB_AC_COMMON`; runs caller-supplied action if enabled.

Risks/study notes: build-time policy, not runtime; validates `$development` is exactly `true`/`false`.

## `sources/binutils-gdb/gdbsupport/signals-state-save-restore.cc`
Purpose: capture and later restore inherited process signal dispositions and masks.

Key symbols: static `original_signal_actions[NSIG]`, `original_signal_mask`; `save_original_signals_state(bool quiet)`, `restore_original_signals_state()`.

Dependencies/integration: requires `HAVE_SIGACTION`; uses `gdb_sigmask`, `sigaction`, `strsignal`, `perror_with_name`, raw `fprintf(stderr, ...)` during early startup.

Risks/study notes: warns if custom handlers were already installed before GDB captured baseline state, because spawned inferiors may not inherit original environment semantics correctly.

## `sources/binutils-gdb/gdbsupport/signals-state-save-restore.h`
Purpose: declarations for saving/restoring the original signal state around inferior spawning.

Key symbols: `save_original_signals_state`, `restore_original_signals_state`.

Dependencies/integration: supports transparency when `exec` would otherwise preserve ignored signals and masks.

Risks/study notes: comments document exact motivation: restore parent-inherited state before `exec`ing debuggee.

## `sources/binutils-gdb/gdbsupport/signals.cc`
Purpose: translation layer between host signal numbers and GDB’s portable `enum gdb_signal`, plus string/name metadata.

Key symbols: static `signals[]` table from `gdb/signals.def`; `gdb_signal_to_symbol_string`, `gdb_signal_to_string`, `gdb_signal_to_name`, `gdb_signal_from_name`, `gdb_signal_from_host`, `gdb_signal_to_host_p`, `gdb_signal_to_host`, helper `do_gdb_signal_to_host`.

Dependencies/integration: heavy use of host preprocessor signal availability; also maps Mach exceptions and realtime signals using `REALTIME_LO/HI`.

Risks/study notes: large platform matrix means correctness depends on compile-time macros; realtime mapping assumes GDB enum blocks align to specific numeric ranges; unsupported reverse mappings warn and return zero.

## `sources/binutils-gdb/gdbsupport/string-set.h`
Purpose: string interning set that returns stable `const char*` pointers for deduplicated strings.

Key symbols: `gdb::string_set`, overloads of `insert`; internal `local_string` owning `unique_xmalloc_ptr<char>`, transparent `str_eq` and `str_hash`; backing `gdb::unordered_set`.

Dependencies/integration: depends on `gdbsupport/unordered_set.h`, `std::string_view`, and `ankerl::unordered_dense` hashing.

Risks/study notes: avoids `std::string` specifically to prevent small-string-optimization relocation from invalidating stored pointers; pointer lifetime is tied to the set object.

## `sources/binutils-gdb/gdbsupport/symbol.h`
Purpose: abstract declaration for minimal symbol lookup by name and optional objfile scope.

Key symbols: `find_minimal_symbol_address(const char *name, CORE_ADDR *addr, struct objfile *objfile)`.

Dependencies/integration: implemented by the client side, not by gdbsupport itself; shared contract between common code and debugger-side symbol facilities.

Risks/study notes: if `objfile` scoping is unsupported, implementation must throw rather than silently ignore it.

## `sources/binutils-gdb/gdbsupport/task-group.cc`
Purpose: groups several thread-pool tasks and triggers a final callback after all tasks complete.

Key symbols: `gdb::task_group::impl`, `add_task`, `start`; destructor of `impl` runs `m_done` iff started; each posted lambda captures `shared_this`.

Dependencies/integration: depends on `thread-pool.h`; lifetime is managed via `std::shared_ptr` so the impl outlives the facade until all tasks finish.

Risks/study notes: `done` runs from `impl` destructor on the last task’s thread; task functions are documented as non-throwing, because exceptions through detached/asynchronous completion paths would be problematic.

## `sources/binutils-gdb/gdbsupport/task-group.h`
Purpose: facade API for batching tasks onto the global thread pool with a completion callback.

Key symbols: `task_group(std::function<void()>&& done)`, `add_task`, `start`, hidden `impl`.

Dependencies/integration: thin wrapper around heap-allocated implementation shared with running tasks.

Risks/study notes: one-shot object: tasks must be added before `start`, and `start` resets `m_task`.

## `sources/binutils-gdb/gdbsupport/tdesc.cc`
Purpose: implementation of target-description data model helpers, named-type lookup, feature/type/register construction, equality, and XML printing.

Key symbols: `tdesc_reg` ctor resolves `tdesc_type`; predefined type table `tdesc_predefined_types`; `tdesc_feature::accept` and `operator==`; creators `tdesc_create_reg/vector/struct/union/flags/enum`, mutators `tdesc_set_struct_size`, `tdesc_add_field`, `tdesc_add_typed_bitfield`, `tdesc_add_bitfield`, `tdesc_add_flag`, `tdesc_add_enum_value`; XML visitor `print_xml_feature::*`.

Dependencies/integration: depends on `tdesc.h`, `osabi`/architecture helpers declared elsewhere, `string_appendf`, `error`, visitor pattern.

Risks/study notes: target-defined and predefined types share one lookup namespace; XML output intentionally rejects builtin type emission directly and expects them to be referenced, not defined; equality compares deep contents but allows pointer identity shortcut.

## `sources/binutils-gdb/gdbsupport/tdesc.h`
Purpose: public target-description model and visitor API for registers, types, features, and target descriptors.

Key symbols: visitor `tdesc_element_visitor`; base `tdesc_element`; data types `tdesc_reg`, `tdesc_type`, `tdesc_type_builtin`, `tdesc_type_vector`, `tdesc_type_with_fields`, `tdesc_feature`; creation/query functions for target descs, architecture, osabi, compatible entries, types, fields, and XML output; smart-pointer aliases for `target_desc`.

Dependencies/integration: shared contract between GDB/gdbserver/common tdesc generation and consumption; uses `osabi.h` and many ownership-bearing `std::unique_ptr` aliases.

Risks/study notes: actual `target_desc` implementation is opaque and has distinct deleter implementations in GDB vs gdbserver; field encoding overuses `start/end` for both bitfield positions and enum values, which is compact but semantically mixed.

## `sources/binutils-gdb/gdbsupport/thread-pool.cc`
Purpose: implementation of the global worker-thread pool used by parallel utilities.

Key symbols: singleton `thread_pool::g_thread_pool = new thread_pool()`, `thread_count`, `set_thread_count`, `do_post_task`, `thread_function`; platform-specific `set_thread_name` helpers; detached worker threads; optional alternate signal stack in workers.

Dependencies/integration: gated by `CXX_STD_THREAD`; depends on `alt-stack.h`, `block-signals.h`, `<thread>`, mutex/condition variable machinery, and platform APIs for naming threads.

Risks/study notes: pool is intentionally leaked to avoid shutdown hangs with detached threads waiting on condition variables; tasks posted before sizing assert-fail; setting thread count smaller enqueues empty-optionals as termination sentinels.

## `sources/binutils-gdb/gdbsupport/thread-pool.h`
Purpose: public API for GDB’s singleton thread pool and future-returning task submission.

Key symbols: `thread_pool`, static `g_thread_pool`, `set_thread_count`, `thread_count`, overloaded `post_task` for `void` and `T` return types.

Dependencies/integration: depends on `cxx-thread.h` abstractions, `std::packaged_task`, `future`, mutex/queue types when threading is enabled.

Risks/study notes: when `CXX_STD_THREAD` is false, tasks run synchronously and futures are trivial; API shape hides that fallback, so callers should not assume parallelism.

## `sources/binutils-gdb/gdbsupport/traits.h`
Purpose: common metaprogramming helpers, especially the detection idiom and readable boolean trait combinators.

Key symbols: `nonesuch`; `is_detected`, `detected_t`, `detected_or_t`, `is_detected_exact`, `is_detected_convertible`; aliases `Not`, `Or`, `And`, `Requires`; `RequireLongest`.

Dependencies/integration: foundational utility used by many SFINAE-heavy headers like `poison.h`, `packed.h`, `scope-exit.h`.

Risks/study notes: this is “concepts-light” infrastructure for pre-C++20 style constraints; `RequireLongest` is a narrow convenience alias for `LONGEST`/`ULONGEST`.

## `sources/binutils-gdb/gdbsupport/underlying.h`
Purpose: simple helper to convert enum values to underlying integral type.

Key symbols: `to_underlying(E val)`.

Dependencies/integration: lightweight replacement for C++23 `std::to_underlying`.

Risks/study notes: assumes `E` is an enum because it unconditionally uses `std::underlying_type<E>::type`.

## `sources/binutils-gdb/gdbsupport/unordered_dense/stl.h`
Purpose: bundled upstream support header for `ankerl::unordered_dense`, supplying STL/platform includes and PMR configuration macros.

Key symbols: version banner `4.8.0`; macros `ANKERL_MEMORY_RESOURCE_IS_BAD`, `ANKERL_UNORDERED_DENSE_PMR`; conditional `<memory_resource>` / `<experimental/memory_resource>` inclusion; Windows/GCC-specific workaround logic.

Dependencies/integration: forms the portability/config surface for GDB’s adopted dense hash containers, including `string-set` via `gdb::unordered_set`.

Risks/study notes: ABI/build behavior depends on target platform, MinGW/GCC version, and `_WIN32_WINNT`; this file is third-party vendor code, so downstream changes should be minimized and tracked separately.
