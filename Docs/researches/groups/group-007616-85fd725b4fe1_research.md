## `sources/pkg-config/glib/glib/glib.py`
- **Purpose:** GDB helper script for GLib debugging: pretty-printers for `GList`, `GSList`, `GHashTable`, quark-to-string lookup, and a custom `gforeach` command.
- **Important symbols:** `read_global_var()`, `g_quark_to_string()`, printer classes (`GListNodePrinter`, `GSListNodePrinter`, `GListPrinter`, `GHashPrinter`), `pretty_printer_lookup()`, `register()`, `ForeachCommand`.
- **Dependencies/integration:** Uses the `gdb` Python API and assumes GLib internals/global symbols like `quarks`/`g_quarks`, `quark_seq_id`/`g_quark_seq_id`, and `g_str_hash` are visible in the debuggee. `register()` appends into `obj.pretty_printers`.
- **Risks:** Python 2-era code (`long()`, iterator `next()` methods) and symbol-name fallbacks make it version/tooling sensitive. `read_global_var()` can be shadowed by locals, as the file comments note.
- **Study notes:** `GHashPrinter` heuristically treats keys as strings if `hash_func == g_str_hash`; list printers intentionally avoid recursive node expansion by printing raw pointers.

## `sources/pkg-config/glib/glib/glib.rc.in`
- **Purpose:** Windows version-resource template for the GLib DLL.
- **Important configuration:** Substitutes Autotools/libtool variables such as `@GLIB_MAJOR_VERSION@`, `@GLIB_MINOR_VERSION@`, `@GLIB_MICRO_VERSION@`, `@GLIB_VERSION@`, and `@LT_CURRENT_MINUS_AGE@`.
- **Dependencies/integration:** Includes `<winver.h>` and emits `VS_VERSION_INFO` metadata for the produced `libglib-2.0-*.dll`.
- **Risks:** Resource identity is tightly coupled to libtool ABI versioning placeholders; wrong substitutions would produce misleading Windows DLL metadata.
- **Study notes:** This is packaging/build metadata, not runtime logic; it matters for Windows binary identification and installer/tooling behavior.

## `sources/pkg-config/glib/glib/glib.stp.in`
- **Purpose:** SystemTap probe definitions for GLib runtime tracing.
- **Important symbols:** Global associative array `gquarks`; probe aliases like `glib.quark_new`, `glib.mem_alloc`, `glib.mem_free`, `glib.mem_realloc`, `glib.slice_alloc`, `glib.slice_free`.
- **Dependencies/integration:** Attaches to statically named USDT markers in `libglib-2.0.so.0.@LT_CURRENT@.@LT_REVISION@` under `@ABS_GLIB_RUNTIME_LIBDIR@`. Relies on probe marks such as `quark__new`, `mem__alloc`, `slice__free`.
- **Risks:** Probe paths and SONAME/version placeholders must match the built library exactly; instrumentation is ABI/version-sensitive.
- **Study notes:** The first probe caches quark strings by `(pid(), $arg2)` for later consumers. The public `probe glib.*` aliases mostly normalize arguments into `probestr` and named fields.

## `sources/pkg-config/glib/glib/glib_trace.h`
- **Purpose:** Compile-time wrapper for DTrace/SystemTap probe insertion.
- **Important symbols/configuration:** Requires `config.h` first via `SIZEOF_CHAR` check; gates behavior on `HAVE_DTRACE`; defines `TRACE(probe)` as either `probe` or empty.
- **Dependencies/integration:** Includes generated `glib_probes.h` only when tracing support is enabled.
- **Risks:** Inclusion order is mandatory. If build configuration omits `HAVE_DTRACE`, all probe sites compile away.
- **Study notes:** This is a minimal indirection layer so callsites can write `TRACE(...)` without sprinkling `#ifdef HAVE_DTRACE` everywhere.

## `sources/pkg-config/glib/glib/glibintl.h`
- **Purpose:** Internal i18n/string-marking macros for GLib.
- **Important symbols:** `glib_gettext()`, `glib_pgettext()`, `_`, `P_`, `C_`, `N_`, `I_`.
- **Dependencies/integration:** Requires `config.h` first; includes `<libintl.h>` only when `ENABLE_NLS` is set. Uses GLib types/macros like `gchar`, `gsize`, `GLIB_AVAILABLE_IN_ALL`, `G_GNUC_FORMAT`.
- **Risks:** `C_` depends on `strlen(Context)` and concatenated `"context\004string"` encoding; behavior changes substantially between NLS-enabled and disabled builds.
- **Study notes:** When NLS is off, many gettext-like APIs are stubbed as identity macros. `I_` is not translation-related; it interns static strings with `g_intern_static_string()`.

## `sources/pkg-config/glib/glib/glist.c`
- **Purpose:** Implementation of GLib’s doubly-linked list container.
- **Important symbols:** Allocation helpers `_g_list_alloc/_alloc0/_free1`; core mutators `g_list_append/prepend/insert/insert_before/concat/remove/remove_all/remove_link/delete_link/reverse`; queries `g_list_nth/find/index/last/first/length`; traversal `g_list_foreach`; copying `g_list_copy`, `g_list_copy_deep`; sorting via `g_list_insert_sorted_real`, `g_list_sort_real`, `g_list_sort_merge`.
- **Dependencies/integration:** Uses slice allocator APIs from `gslice.h`, diagnostics from `gmessages.h`, and GLib callback typedefs from `glist.h`. Public ABI is defined in `glist.h`.
- **Risks:** Many operations are linear (`append`, `last`, `length`, `find`); callers must retain returned head pointers. `_g_list_remove_link()` warns on corrupted bidirectional links rather than repairing them fully.
- **Study notes:** Nodes are container-only; payload ownership is external except in helpers like `g_list_free_full()`. Sorting is a stable merge sort over linked lists, implemented without array conversion.

## `sources/pkg-config/glib/glib/glist.h`
- **Purpose:** Public declaration of the `GList` ABI and list APIs.
- **Important symbols:** `struct _GList { gpointer data; GList *next; GList *prev; }`, function prototypes for allocation, mutation, traversal, sorting, and macros `g_list_previous()` / `g_list_next()`.
- **Dependencies/integration:** Public header guarded to only be included via `<glib.h>` or during GLib compilation. Includes `<glib/gmem.h>` and `<glib/gnode.h>` for types like `gpointer`, `GCompareFunc`, `GDestroyNotify`.
- **Risks:** The struct layout is public ABI, so field ordering and names are effectively frozen. Many functions are annotated `G_GNUC_WARN_UNUSED_RESULT`, signaling that ignoring returned heads is a common bug.
- **Study notes:** Versioned availability markers show API evolution, notably `g_list_copy_deep()` as `GLIB_AVAILABLE_IN_2_34`.

## `sources/pkg-config/glib/glib/gmacros.h`
- **Purpose:** Central portability/compiler-feature macro layer used across public GLib headers.
- **Important symbols:** GCC/MSC attribute wrappers (`G_GNUC_*`, `G_DEPRECATED`, `G_UNAVAILABLE`), static assertions (`G_STATIC_ASSERT`), stringification/paste helpers, `G_BEGIN_DECLS`/`G_END_DECLS`, utility macros (`MAX`, `MIN`, `ABS`, `CLAMP`, `G_N_ELEMENTS`), branch prediction (`G_LIKELY`, `G_UNLIKELY`), structure offset/member helpers.
- **Dependencies/integration:** Intentionally standalone except for `<stddef.h>`; cannot include other GLib headers. Included transitively by much of GLib’s public API surface.
- **Risks:** Macro arguments can have side effects if misused (`MAX/MIN/ABS/CLAMP`). Behavior depends heavily on compiler/version feature tests.
- **Study notes:** This file shapes both source compatibility and ABI annotations by controlling deprecation markers, extern declarations, and calling-contract attributes in installed headers.

## `sources/pkg-config/glib/glib/gmain-internal.h`
- **Purpose:** Private internal header for main-loop functionality not exposed publicly.
- **Important symbols:** `_g_main_create_unix_signal_watch(int signum)`.
- **Dependencies/integration:** Usable only during GLib compilation (`#error` otherwise); includes `gmain.h` and exposes an internal factory returning `GSource *`.
- **Risks:** Private API only; consumers outside GLib must not rely on it.
- **Study notes:** The single declaration matches the UNIX signal watch implementation in `gmain.c`.

## `sources/pkg-config/glib/glib/gmain.c`
- **Purpose:** Core implementation of GLib’s event loop, source lifecycle, polling, timeouts, idles, child watches, thread-default contexts, and worker-context-based UNIX signal dispatch.
- **Important symbols:** Internal structs `GMainContext`, `GMainLoop`, `GSourcePrivate`, `GTimeoutSource`, `GChildWatchSource`, `GUnixSignalWatchSource`, `GPollRec`, `GMainDispatch`; source flags `G_SOURCE_READY`, `G_SOURCE_CAN_RECURSE`, `G_SOURCE_BLOCKED`; public source vtables `g_timeout_funcs`, `g_child_watch_funcs`, `g_idle_funcs`, `g_unix_signal_funcs`.
- **Dependencies/integration:** Pulls in broad GLib infrastructure: threading (`GMutex`, `GCond`, `GPrivate`, `g_thread_*`), collections (`GList`, `GSList`, `GPtrArray`, `GHashTable`, `GQueue`), poll abstraction (`GPollFD`, `g_poll`), wakeup primitive (`GWakeup`), OS APIs (`poll`, `clock_gettime`, `waitpid`, Windows handles/timers). Public API surface is declared in `gmain.h`.
- **Integration role:** This is the scheduler behind `g_main_context_iteration()`, `g_main_loop_run()`, `g_idle_add()`, `g_timeout_add()`, `g_child_watch_add()`, and custom `GSource` implementations. It also hosts a global worker context/thread used to translate async UNIX signals into normal source wakeups.
- **Risks:** Concurrency and lock ordering are central: many helpers require the context lock, and callbacks temporarily drop it. Recursive prepare/check calls are explicitly warned against. Source IDs handle overflow with a hash set fallback. UNIX child watching is sensitive to outside `waitpid()` use; the header comment also states the main loop is incompatible with `fork()` without `exec()`/`exit()`.
- **Study notes:** Read in layers: source attach/destroy/refcounting; prepare/query/check/dispatch cycle; built-in source types; platform branches. `ready_time` support and `g_source_add_unix_fd()` are newer-style mechanisms that reduce dependence on legacy `poll_fds`.

## `sources/pkg-config/glib/glib/gmain.h`
- **Purpose:** Public API/ABI definition for GLib main contexts, loops, sources, and built-in source helpers.
- **Important symbols:** Opaque `GMainContext`/`GMainLoop`; partially exposed `struct _GSource`, `GSourceFuncs`, `GSourceCallbackFuncs`; priorities (`G_PRIORITY_HIGH`, `G_PRIORITY_DEFAULT`, `G_PRIORITY_DEFAULT_IDLE`, etc.); lifecycle APIs (`g_source_attach/destroy/ref/unref`), iteration APIs, timeout/idle/child-watch helpers, UNIX-fd helpers, `G_SOURCE_REMOVE`/`G_SOURCE_CONTINUE`.
- **Dependencies/integration:** Includes `gpoll.h`, `gslist.h`, `gthread.h`. Header is installable and part of GLib’s stable public surface.
- **Risks:** `struct _GSource` layout is public, so extensions depend on exact field semantics. Many APIs are only safe when source/context ownership rules are respected.
- **Study notes:** This header is the contract that `gmain.c` implements. Availability markers document API additions such as thread-default contexts, ready times, and UNIX-fd monitoring.

## `sources/pkg-config/glib/glib/gmappedfile.c`
- **Purpose:** Cross-platform wrapper around file-backed memory mapping with GLib-style errors and refcounting.
- **Important symbols:** `struct _GMappedFile`, `mapped_file_new_from_fd()`, `g_mapped_file_new()`, `g_mapped_file_new_from_fd()`, getters, `g_mapped_file_ref/unref()`, `g_mapped_file_get_bytes()`.
- **Dependencies/integration:** Uses POSIX `open/fstat/mmap/munmap` when available, Windows `CreateFileMapping/MapViewOfFile` on `G_OS_WIN32`, GLib error/reporting APIs, atomic refcounting, and `GBytes`.
- **Integration role:** Provides immutable-or-copy-on-write mapped file access to higher-level GLib/GIO code, with a `GBytes` bridge for APIs expecting byte containers.
- **Risks:** Underlying file mutation can invalidate expectations; writable mappings are private/copy-on-write, not shared writes. Zero-length regular files are a special success case, but other zero-sized objects still fail through mapping. Error text depends on platform errno behavior.
- **Study notes:** Lifetime is refcounted and thread-safe via atomic ops. `g_mapped_file_get_bytes()` retains the mapping by ref’ing the `GMappedFile` and using it as the `GBytes` free-function payload.

## `sources/pkg-config/glib/glib/gmappedfile.h`
- **Purpose:** Public declaration of the mapped-file API.
- **Important symbols:** Opaque `GMappedFile`; constructors from filename and fd; `g_mapped_file_get_length()`, `g_mapped_file_get_contents()`, `g_mapped_file_get_bytes()`, `g_mapped_file_ref/unref()`, deprecated `g_mapped_file_free()`.
- **Dependencies/integration:** Includes `gbytes.h` and `gerror.h`; installable header guarded for inclusion via `<glib.h>`.
- **Risks:** Contents pointer is raw mapped memory, not guaranteed NUL-terminated. The deprecated `g_mapped_file_free()` remains for compatibility.
- **Study notes:** API annotations show ownership and versioning, especially `g_mapped_file_get_bytes()` added in 2.34 and deprecation of manual free in favor of refcounted unref.
