## `sources/binutils-gdb/gdbsupport/configure.ac`
Autoconf entrypoint for `gdbsupport`; it sets canonical build/host/target triples, enables automake/gettext/libiberty/GDB common macros, requires C++17 via `AX_CXX_COMPILE_STDCXX`, and probes key libc/kernel features like `waitpid`, `wait`, `ptrace`, `pipe`/`pipe2`, and `struct user_gcs`. Integration is entirely via generated `config.h` feature macros and `DEVELOPMENT`/`USE_WIN32API`; study it first when platform-specific code elsewhere is gated by `HAVE_*`, and note the dependency on external M4 macros and `../bfd/development.sh`.

## `sources/binutils-gdb/gdbsupport/create-version.sh`
Build helper that generates `version.c` from `version.in` plus `../bfd/version.h`, substituting `BFD_VERSION_DATE` and embedding `version`, `host_name`, and `target_name` globals. It is simple but ABI-relevant because it emits compiled string symbols; risk is reliance on `sed` parsing and the first line of `version.in`.

## `sources/binutils-gdb/gdbsupport/cxx-thread.h`
Threading shim layer: when `CXX_STD_THREAD` is true it aliases `std::thread`/`mutex`/`future` APIs into namespace `gdb`, otherwise it provides single-threaded no-op substitutes for the subset GDB uses. Important symbols are `gdb::mutex`, `gdb::condition_variable`, `gdb::future`, `gdb::thread::id`, and `gdb::this_thread`; the fallback intentionally weakens semantics, so code using it must already tolerate “no real threading”.

## `sources/binutils-gdb/gdbsupport/def-vector.h`
Defines `gdb::def_vector<T>` as `std::vector<T, gdb::default_init_allocator<T>>`, intended for buffers where default-initialization is preferable to zero-fill. Integration is lightweight but performance-sensitive; use it only when uninitialized trivial storage is safe to populate before read.

## `sources/binutils-gdb/gdbsupport/default-init-alloc.h`
Allocator adapter that overrides default construction to use default-initialization (`::new(ptr) U`) instead of value-initialization, defaulting to `std::pmr::polymorphic_allocator` when available or `std::allocator` otherwise. Key pieces are `default_init_allocator`, its `rebind`, and `construct(U *ptr)`; the main risk is accidental use with code that assumes zeroed trivial elements.

## `sources/binutils-gdb/gdbsupport/eintr.h`
Provides `gdb::handle_eintr` plus wrappers like `gdb::waitpid`, `gdb::open`, `gdb::wait`, `gdb::close`, `gdb::read`, `gdb::fcntl`, and `gdb::write` that retry on `EINTR`. It centralizes interrupted-syscall handling for low-level I/O/event code; study conditional wrappers tied to `HAVE_WAITPID`/`HAVE_WAIT`, and note it resets `errno` before each retry.

## `sources/binutils-gdb/gdbsupport/enum-flags.h`
Core type-safe bitflag framework built around `enum_flags<E>` and `DEF_ENUM_FLAGS_TYPE`; it generates constrained global bitwise/comparison operators, blocks mixed-type misuse with deleted overloads, and provides `to_string` support via mapping tables. Dependencies include `traits.h`, `ULONGEST`, and `hex_string`; the main risk area is subtle SFINAE/underlying-type rules, especially the guarded `operator~` which is intentionally disabled for enums that are unsafe for bitwise complement.

## `sources/binutils-gdb/gdbsupport/enumerate.h`
Small range adapter in `gdb::ranges::views` that yields `(index, reference)` tuples during iteration. `enumerate_iterator`, `enumerate_range`, and `enumerate` are straightforward; study note is that the wrapped range may be stored by reference or by value depending on forwarding, so lifetime follows normal forwarding-reference rules.

## `sources/binutils-gdb/gdbsupport/environ.cc`
Implements `gdb_environ`: move assignment, import from host `environ`, mutation, lookup, and `envp()` exposure. Integration role is inferior-process environment construction; risks are raw `char *` ownership, pointer invalidation after mutation, and the extra bookkeeping in `m_user_set_env`/`m_user_unset_env` that remote-target code may depend on.

## `sources/binutils-gdb/gdbsupport/environ.h`
Declares the `gdb_environ` environment container: a `std::vector<char *>` always terminated by `NULL`, plus sets recording user-explicit sets/unsets. Important API is `from_host_environ`, `get`, `set`, `unset`, `envp`, and the move-only ownership model; study it with `environ.cc` because destructor/clear semantics are manual rather than RAII-per-element.

## `sources/binutils-gdb/gdbsupport/errors.cc`
Implements variadic front-ends for warning/error/internal-error APIs, plus `perror_string`, `perror_with_name`, and Windows-specific `strwinerror` / `throw_winerror_with_name`. It integrates all over gdbsupport as the shared fatal/non-fatal reporting layer; the main dependency is that actual sinks (`vwarning`, `verror`, `internal_verror`, etc.) are client-provided.

## `sources/binutils-gdb/gdbsupport/errors.h`
Public error-reporting contract: declares `warning`, `error`, internal-error/warning variants, `perror_*`, `malloc_failure`, and `flush_streams`, with `ATTRIBUTE_PRINTF` and `[[noreturn]]` annotations. This header is foundational because many utility layers throw through it; study especially the “client must provide” hooks and the `internal_error`/`internal_warning` location macros.

## `sources/binutils-gdb/gdbsupport/event-loop.cc`
Implements GDB’s fd/timer/async event loop with global notifier/timer state, `poll`/`select` dual backend, round-robin fairness, and one-handler-per-iteration processing to tolerate handler-side mutation. Key symbols are `gdb_do_one_event`, `add_file_handler`, `delete_file_handler`, `create_timer`, `delete_timer`, `gdb_wait_for_event`, and `poll_timers`; risks are global mutability, no thread-safety, approximate fairness, and many external dependencies (`flush_streams`, async handler hooks, debug printing, platform feature macros).

## `sources/binutils-gdb/gdbsupport/event-loop.h`
Declares the event loop API and the client contracts around it. Important pieces are `handler_func`, `timer_handler_func`, `gdb_do_one_event`, fd/timer registration, required client hooks for async signal/event handling and exception handling, plus `debug_event_loop_kind` and debug macros.

## `sources/binutils-gdb/gdbsupport/event-pipe.cc`
Implements the self-pipe wakeup helper used by the event loop: create nonblocking cloexec pipe, drain it, and mark it by writing a byte. Integration is with signal-to-fd wakeups; risk is intentionally lossy behavior on full pipes (`EAGAIN` ignored) and the `flush` loop stopping on any read failure.

## `sources/binutils-gdb/gdbsupport/event-pipe.h`
Declares `event_pipe`, a move-disabled RAII wrapper around a two-fd self-pipe with `open_pipe`, `close_pipe`, `event_fd`, `flush`, and `mark`. Study note: this is a minimal primitive, not a general message queue; semantics are “wakeup happened”, not “count events”.

## `sources/binutils-gdb/gdbsupport/fileio.cc`
Implements host/File-I/O protocol translation: errno mapping, open-flag/mode translation, big-endian packing helpers, and `host_to_fileio_stat`. This is ABI-facing code for remote file I/O packets; risks are intentionally incomplete enum coverage (`FILEIO_EUNKNOWN`, `-1` on unsupported flags), platform-conditional mode bits, and fixed-width on-wire packing.

## `sources/binutils-gdb/gdbsupport/fileio.h`
Defines the File-I/O protocol constants and wire structs (`fio_stat`, `fio_timeval`) plus conversion APIs. Important symbols are `fileio_open_flag`, `fileio_mode_flag`, `fileio_error`, `host_to_bigendian`, and `host_to_fileio_stat`; study it as a schema/header for protocol compatibility, not just a utility header.

## `sources/binutils-gdb/gdbsupport/filestuff.cc`
Low-level fd/file utilities: fallback `fdwalk`, open-fd marking for post-fork cleanup, cloexec wrappers for files/sockets/pipes, regular-file checks, recursive mkdir, and whole-file reading. Integration is broad across process-launch and filesystem code; risks include platform complexity, ignored close errors, `mkdir_recursive` being explicitly “cheap”, and `read_remainder_of_file` returning empty string on both EOF-empty and read error.

## `sources/binutils-gdb/gdbsupport/filestuff.h`
Public interface for the low-level file helpers, including cloexec wrappers, fd-preservation APIs, file-reading utilities, and `mkdir_recursive`. Key dependencies are `gdb_file_up`, `scoped_fd`, and POSIX `DIR`; study it together with `filestuff.cc` because many semantics are policy-like rather than obvious from signatures.

## `sources/binutils-gdb/gdbsupport/filtered-iterator.h`
Template forward iterator adaptor that skips elements rejected by a default-constructed `FilterFunc`. Important behavior: constructor advances to first accepted element, end is assumed to be default-constructible, and filter state is stored by value; risk is that this only works for iterator/filter types meeting those assumptions.

## `sources/binutils-gdb/gdbsupport/format.cc`
Parses printf-style format strings into typed pieces, handling GDB extensions, escape processing, width/precision `*`, Windows `%I64` conversion, and `%V` value-extension parsing. It integrates with higher-level formatted-print code via `format_pieces`; risks are strict fatal validation through `error`, partial escape support, and subtle compatibility logic around length modifiers and platform printf behavior.

## `sources/binutils-gdb/gdbsupport/format.h`
Declares the parsed-format model: `argclass`, `format_piece`, and `format_pieces`, plus the MinGW `USE_PRINTF_I64` configuration. Study note: `format_pieces` stores substrings in one NUL-separated buffer and iterates piece metadata, so callers need to use `piece_str()` rather than keep raw pointers across object lifetime changes.

## `sources/binutils-gdb/gdbsupport/forward-scope-exit.h`
Builds a named scope-exit type around a specific cleanup function using `std::bind` and `scope_exit_base`. The key macro is `FORWARD_SCOPE_EXIT(FUNC)`; integration value is when a reusable or optional cleanup type is needed, and the main semantic note is that constructor arguments are captured for deferred invocation.

## `sources/binutils-gdb/gdbsupport/function-view.h`
Implements `gdb::function_view`, a non-owning, type-erased callable reference with light weight (union + invoker pointer), plus `make_function_view` and callable-signature deduction machinery. It is a core callback abstraction for transient invocation paths; the main risk is dangling/lifetime misuse because it never owns the callable and calling a null view is undefined.

## `sources/binutils-gdb/gdbsupport/gdb-checked-static-cast.h`
Defines `gdb::checked_static_cast` for related polymorphic pointer/reference types, using `dynamic_cast` assertions in `DEVELOPMENT` builds and `static_cast` otherwise. It is a debugging aid for downcasts/upcasts; study the documented limitation that some virtual-base cases can pass the runtime check yet still be invalid for the final `static_cast`.

## `sources/binutils-gdb/gdbsupport/gdb-dlfcn.cc`
Portable shared-library loader wrapper over `dlopen`/`dlsym`/`dlclose` or Win32 `LoadLibrary`/`GetProcAddress`, with an unsupported-platform branch that asserts unreachable. Integration is plugin/optional-library loading; risks are platform-dependent error text, raw `void *` symbol typing, and hard failure via `error` on load failure.

## `sources/binutils-gdb/gdbsupport/gdb-dlfcn.h`
Declares `gdb_dlhandle_up`, `gdb_dlopen`, `gdb_dlsym`, and `is_dl_available`. This is a thin RAII/API boundary around dynamic loading; study it with the `.cc` file for the exact failure behavior.

## `sources/binutils-gdb/gdbsupport/gdb-hashtab.h`
Minimal RAII wrappers for libiberty hash tables: `htab_up`, `htab_deleter`, and `htab_delete_entry<T>`. Its role is memory-safety glue around `hashtab.h`; no logic risk beyond matching entry deleters to allocation style.

## `sources/binutils-gdb/gdbsupport/gdb-sigmask.h`
Macro wrapper selecting `pthread_sigmask` or `sigprocmask` as `gdb_sigmask` when supported. This file is pure portability policy; the only real risk is compile-time feature mismatches, which it explicitly treats as an error.

## `sources/binutils-gdb/gdbsupport/gdb-xfree.h`
Defines templated `xfree(T*)`, which statically restricts freeing to types considered safe by `IsFreeable` and then calls `free`/`GNULIB_NAMESPACE::free`. Integration is broad in older C-style ownership paths; study note is that it deliberately rejects non-POD-like types to prevent mismatched deallocation style.

## `sources/binutils-gdb/gdbsupport/gdb_argv_vec.h`
Move-only owner for `std::vector<char *>` that frees contained strings via `free_vector_argv` on destruction and assignment. It is aimed at `execve`-style argument vectors; risk is that it owns strings but does not append a trailing `NULL`, so callers must know whether the target API needs one.

## `sources/binutils-gdb/gdbsupport/gdb_assert.h`
Defines `gdb_assert` and `gdb_assert_not_reached` in terms of `internal_error_loc`, preserving GDB-style reporting rather than standard `assert`. Integration is ubiquitous; these are fatal programmer-error paths, not recoverable checks.

## `sources/binutils-gdb/gdbsupport/gdb_binary_search.h`
Simple iterator-based binary search returning an iterator rather than `bool`, with a tri-state comparator `comp(a,b)`. It wraps `std::lower_bound`; study note is that correctness depends entirely on the comparator’s ordering matching the sorted range.

## `sources/binutils-gdb/gdbsupport/gdb_file.h`
Defines `gdb_file_up`, a `std::unique_ptr<FILE, gdb_file_deleter>`. This is a tiny RAII primitive used by file helpers; risk is just standard `FILE*` ownership assumptions.

## `sources/binutils-gdb/gdbsupport/gdb_locale.h`
Locale/NLS wrapper that conditionally includes `<locale.h>`, `<libintl.h>`, `langinfo.h`, and defines `_` / `N_` macros. This is configuration glue for translated diagnostics and charset discovery.

## `sources/binutils-gdb/gdbsupport/gdb_obstack.cc`
Implements `obconcat`, concatenating a NULL-terminated varargs list of strings into obstack storage. It is a small helper atop the broader obstack wrapper; ABI impact is low but memory-lifetime is entirely tied to the target obstack.

## `sources/binutils-gdb/gdbsupport/gdb_obstack.h`
Obstack convenience layer: typed zeroed allocation, placement-new allocation, string duplication helpers, `auto_obstack`, and `allocate_on_obstack`. Key risks are the usual obstack ones: bulk lifetime, destructor bypass for trivially-managed data, and the need to match object traits (`IsMallocable` / `IsFreeable`) to allocation style.

## `sources/binutils-gdb/gdbsupport/gdb_proc_service.h`
Compatibility header for `proc_service.h`/`libthread_db` integration, including fallback typedefs/APIs when the system lacks native headers and `PS_EXPORT` visibility forcing. This is highly ABI-sensitive: types like `lwpid_t`, `prgregset_t`, and callback signatures must match external thread-debug libraries exactly.

## `sources/binutils-gdb/gdbsupport/gdb_ref_ptr.h`
Reference-counted smart pointer template parameterized by an external policy with `incref`/`decref`. It supports converting copy/move operations, explicit ownership transfer via constructor/reset, and `new_reference`; risk is that correctness depends on caller policy and object lifetime discipline rather than internal synchronization.

## `sources/binutils-gdb/gdbsupport/gdb_regex.cc`
Implements `compiled_regex`: constructor compiles with `regcomp` and throws `error` with a buffer sized via `regerror`, destructor calls `regfree`, and methods forward to `regexec`/`re_search`. Integration is RAII around POSIX regex; the main practical note is the use of `gdb::def_vector<char>` to avoid unnecessary zero-init in temporary error buffers.

## `sources/binutils-gdb/gdbsupport/gdb_regex.h`
Declares the `compiled_regex` RAII wrapper over `regex_t`. It exists to make “compiled or fail” the only construction mode; study it together with the implementation for error behavior and non-copyable lifetime.

## `sources/binutils-gdb/gdbsupport/gdb_select.h`
Declares `gdb_select` plus `interruptible_select`, the latter layering quit-flag semantics over blocking select. This is a portability/event-loop boundary; dependencies on external quit-flag machinery are intentional and not implemented here.

## `sources/binutils-gdb/gdbsupport/gdb_setjmp.h`
Macro portability shim choosing `sigsetjmp`/`siglongjmp` when available, otherwise `setjmp`/`longjmp`. Integration role is preserving signal-mask semantics where possible; study note is that the fallback explicitly ignores the `val` argument on save.

## `sources/binutils-gdb/gdbsupport/gdb_signals.h`
Declares target-signal translation helpers between host integers and `enum gdb_signal`, plus name/string lookups. This is interface-only here; integration is debugger/target signal normalization.

## `sources/binutils-gdb/gdbsupport/gdb_splay_tree.h`
Tiny RAII wrapper exposing `gdb_splay_tree_up` with a deleter calling `splay_tree_delete`. No logic of its own; it just aligns C splay-tree lifetime with C++ ownership.

## `sources/binutils-gdb/gdbsupport/gdb_sys_time.h`
Includes `<sys/time.h>` and on MinGW-w64 undefines gnulib’s replacement `timeval`/`gettimeofday` to avoid ABI conflicts with native libraries like Winsock. This is subtle portability glue; study it when mixing gnulib and native Windows APIs.

## `sources/binutils-gdb/gdbsupport/gdb_tilde_expand.cc`
Implements tilde expansion using `glob`, but only for the leading `~` component so non-existent trailing path segments are preserved. Key pieces are RAII `gdb_glob` and `gdb_tilde_expand`; risks are dependency on `glob` semantics and hard failure when the tilde target user/home cannot be resolved.

## `sources/binutils-gdb/gdbsupport/gdb_tilde_expand.h`
Declares `gdb_tilde_expand` and overloads for `std::string` and `gdb::unique_xmalloc_ptr<char>`. This is a thin convenience header; semantics come from the `.cc` file’s partial-expansion strategy.

## `sources/binutils-gdb/gdbsupport/gdb_unique_ptr.h`
Defines `gdb::unique_xmalloc_ptr`, `xfree_deleter`, `noop_deleter`, duplication helpers (`make_unique_xstrdup`, `make_unique_xstrndup`), and string concatenation overloads. It is central glue between C allocation APIs and C++ RAII; risk is mainly around remembering that ownership assumes `xfree`-compatible allocation.

## `sources/binutils-gdb/gdbsupport/gdb_unlinker.h`
RAII helper `gdb::unlinker` that unlinks a stored filename on scope exit unless `keep()` is called. Study note: it stores a raw `const char *` view, not an owned string, so the filename storage must outlive the unlinker.

## `sources/binutils-gdb/gdbsupport/gdb_vecs.cc`
Implements helpers that split delimiter-separated strings into `std::vector<gdb::unique_xmalloc_ptr<char>>`, including path splitting on `DIRNAME_SEPARATOR`. Integration is utility-level for search paths and token lists; risks are preserved empty fields and per-field heap allocation.

## `sources/binutils-gdb/gdbsupport/gdb_vecs.h`
Declares the string-splitting APIs and generic `unordered_remove` / `ordered_remove` vector helpers. Important study note: `unordered_remove` intentionally does not preserve order, which matters if callers rely on stable element ordering.

## `sources/binutils-gdb/gdbsupport/gdb_wait.cc`
Windows-only support code translating fatal exception exit statuses to approximate POSIX terminating signals. It backs the wait macros in the header; the main risk is heuristic misclassification if a program exits normally with a high-bit-set status.

## `sources/binutils-gdb/gdbsupport/gdb_wait.h`
Portability header defining missing `wait`/`waitpid` status macros and flags, with special MinGW logic delegating `WTERMSIG` to `windows_status_to_termsig`. This is ABI-facing status interpretation glue; study it whenever portable inferior-exit handling matters.

## `sources/binutils-gdb/gdbsupport/host-defs.h`
Basic host constants: target/host char bit widths and platform-specific directory/path separators plus a few DOS/Windows feature macros. It is low-level configuration state consumed by path and I/O helpers.

## `sources/binutils-gdb/gdbsupport/intrusive_list.h`
Full intrusive doubly-linked list template with base/member-node adaptation, forward/reverse iterators, splice/insert/erase, and explicit unlink-state tracking via `INTRUSIVE_LIST_UNLINKED_VALUE`. It avoids allocation and keeps element lifetime external; risks are strong invariants around linking/unlinking, no ownership, and easy misuse if nodes are moved/destroyed while linked.

## `sources/binutils-gdb/gdbsupport/iteration-status.h`
Defines `enum class iteration_status { keep_going, stop }` for callback return clarity. This is small but valuable API vocabulary to avoid ambiguous `bool` conventions.

## `sources/binutils-gdb/gdbsupport/iterator-range.h`
Generic wrapper exposing begin/end iterators as a range, with optional default-constructed end and convenience `size()`/`empty()`. Integration is mostly syntactic; note that `size()` can be O(n) for non-random-access iterators.

## `sources/binutils-gdb/gdbsupport/job-control.cc`
Implements Unix job-control detection and process-group setup via `have_job_control()` and `gdb_setpgid()`, with multiple platform branches (`setpgid`, `setpgrp`). This is inferior-launch/session control glue; risks are compile-time platform variability and the global mutable `job_control` flag.

## `sources/binutils-gdb/gdbsupport/job-control.h`
Declares the job-control API and global `job_control` state. It is a small interface header whose semantics depend heavily on the platform-conditional implementation.

## `sources/binutils-gdb/gdbsupport/libiberty.m4`
Autoconf macro `libiberty_INIT` that checks `long long` presence/size and declarations for a set of libc functions (`basename`, `ffs`, `asprintf`, `snprintf`, `strto*`, `strverscmp`, etc.). Its integration role is to seed feature macros consumed by libiberty-using code in this subtree.

## `sources/binutils-gdb/gdbsupport/netstuff.cc`
Implements connection-spec parsing for strings like `tcp:host:port`, `udp6:[addr]:port`, with IPv6 heuristics, bracket handling, default-host fallback, and hint mutation (`ai_family`, `ai_socktype`, `ai_protocol`). This is network setup glue; the main risk is parser subtlety around IPv6/bracket forms and the fact that malformed specs hard-fail via `error`.

## `sources/binutils-gdb/gdbsupport/netstuff.h`
Declares `scoped_free_addrinfo`, `parsed_connection_spec`, and the parsing APIs. Study note: this header is about parsing and addrinfo lifetime only; actual socket creation/use is elsewhere.

## `sources/binutils-gdb/gdbsupport/new-op.cc`
Overrides global `new`/`delete` (except under ASan) to route allocation failure through GDB’s `malloc_failure` path and keep deallocation consistent with `malloc`/`free`. This is runtime-wide behavior with ABI implications; key risks are interaction with sanitizers/tooling, the global nature of replacement operators, and dependence on GDB-specific exception types like `gdb_quit_bad_alloc`.
