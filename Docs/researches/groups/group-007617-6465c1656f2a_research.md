## `sources/pkg-config/glib/glib/gmarkup.c`
- Implements GLib’s incremental “simple XML subset” parser and writer helpers. Core state lives in `GMarkupParseContext`, with a byte-oriented state machine `GMarkupParseState` covering tag open/close, attributes, text, passthrough sections, and terminal `STATE_ERROR`.
- Important symbols: `g_markup_parse_context_new/ref/unref/free`, `g_markup_parse_context_parse/end_parse`, subparser support via `g_markup_parse_context_push/pop`, escaping via `g_markup_escape_text`, formatted escaping via `g_markup_{v,}printf_escaped`, and attribute decoding via `g_markup_collect_attributes`.
- Dependencies are mostly core GLib utilities: `GString`, `GSList`, atomics, slice allocation, UTF-8 helpers, localized error formatting, and test/debug macros like `g_return_*`. It relies on caller-supplied `GMarkupParser` callbacks for semantic handling.
- Integration role: this is the engine behind the public `gmarkup.h` API. It parses incrementally across arbitrary chunk boundaries, caches partial tokens in `partial_chunk`, tracks currently open tags in `tag_stack`, and normalizes/decodes entities before dispatching to `start_element`, `text`, `passthrough`, and `end_element`.
- Risks: parser correctness depends on many fine-grained transitions; malformed callback behavior can leak subparser user data unless `g_markup_parse_context_pop()` is paired correctly. `set_error()` computes `s_valid` but passes `s` to `set_error_literal()`, so the apparent “make error UTF-8 safe” intent is not actually used in the visible code.
- Study notes: the hot path optimizes ASCII names with `name_validate()` and falls back to UTF-8-aware `slow_name_validate()`. `unescape_gstring_inplace()` is central: it rewrites text/attribute buffers in place, normalizes XML newlines, handles numeric and named entities, and distinguishes attribute-value normalization from element text.

## `sources/pkg-config/glib/glib/gmarkup.h`
- Declares the public API and contracts for the lightweight markup parser/writer.
- Important symbols: `GMarkupError`, `GMarkupParseFlags`, opaque `GMarkupParseContext`, callback vtable `GMarkupParser`, escape helpers, subparser push/pop, and `GMarkupCollectType` for attribute extraction.
- Dependencies are limited and deliberate: `gerror.h` for `GError`, `gslist.h` for exposing the element stack, and GLib visibility/version macros for ABI control.
- Integration role: this header defines the stable ABI surface that `gmarkup.c` implements. The callback signatures and flags here determine how applications integrate custom semantic parsing on top of the generic tokenizer/state machine.
- Risks: callers must honor lifetime and control-flow rules documented here, especially that parser callbacks may raise errors and that `push()`/`pop()` must be paired across matching element boundaries.
- Study notes: the header makes clear that passthrough handling is a first-class part of the API, and that `g_markup_collect_attributes()` is intended to reduce repetitive validation logic in `start_element` handlers.

## `sources/pkg-config/glib/glib/gmem.c`
- Implements GLib’s allocator front-end: fatal allocators (`g_malloc`, `g_malloc0`, `g_realloc`), non-fatal “try” variants, overflow-checked `_n` helpers, allocator virtualization, and optional memory profiling.
- Important symbols: global `glib_mem_vtable`, `g_mem_set_vtable`, `g_mem_is_system_malloc`, `g_clear_pointer`, `SIZE_OVERFLOWS`, and profiler entry points `glib_mem_profiler_table` / `g_mem_profile`.
- Dependencies include GLib init/debug/thread facilities, trace hooks (`glib_trace.h`), and system allocation functions. `g_clear_pointer()` uses atomic pointer CAS from GLib threading primitives.
- Integration role: this file is foundational infrastructure used throughout GLib. Higher-level allocation macros in `gmem.h` route into these functions, and gnulib code in this subset is explicitly redirected to these allocators.
- Risks: allocation failure in the fatal APIs calls `g_error()`, which aborts; consumers must use `g_try_*` when recovery matters. `g_mem_set_vtable()` is global, mutable only once, and documented as startup-only; using it late can create allocator mismatch across the process.
- Study notes: profiler mode wraps allocations with two `gsize` header fields to track free count and size, intentionally “leaks” freed blocks to detect double frees, and prints bucketed statistics. Overflow protection is centralized in `_n` helpers and compile-time-aware macros in the header.

## `sources/pkg-config/glib/glib/gmem.h`
- Declares GLib’s memory API, allocator vtable, and convenience allocation macros.
- Important symbols: `GMemVTable`, `g_malloc/g_malloc0/g_realloc`, `g_try_*`, overflow-safe `*_n` functions, `g_clear_pointer`, `g_mem_set_vtable`, `g_mem_is_system_malloc`, `glib_mem_profiler_table`, and macros `g_new`, `g_new0`, `g_renew`, `g_try_new*`.
- Dependencies are minimal: `gtypes.h` plus GLib compile/visibility macros. The header exposes ABI-affecting attributes like `G_GNUC_ALLOC_SIZE*`.
- Integration role: this is the main allocation interface consumed across GLib and user code. The `_G_NEW` / `_G_RENEW` macros opportunistically avoid runtime overflow helpers when the compiler can prove multiplication safety.
- Risks: allocator mixing is explicitly unsafe if a custom vtable is installed. `g_clear_pointer` requires the pointed-to storage to be pointer-sized and uses atomic exchange semantics, so misuse with non-pointer storage is invalid.
- Study notes: `G_MEM_ALIGN` is computed from pointer/long size, and the macro layer is a performance/diagnostic boundary: typed convenience on top, centralized checked implementations underneath.

## `sources/pkg-config/glib/glib/gmessages-private.h`
- Small internal header exposing two non-public logging control functions: `_g_log_set_exit_on_fatal()` and `_g_log_abort()`.
- Dependencies are intentionally narrow: it only includes the public `glib/gmessages.h` API and marks the declarations `G_GNUC_INTERNAL`.
- Integration role: this separates private runtime control hooks from the public logging ABI. Other GLib internals can switch fatal behavior to `_exit(1)` and invoke the common abort path without exporting those details.
- Risks: none visible beyond the obvious process-termination semantics.
- Study notes: this header is a good signal that fatal logging behavior is shared internal infrastructure, not just `gmessages.c` local state.

## `sources/pkg-config/glib/glib/gmessages.c`
- Implements GLib’s logging/message subsystem: log domains and handlers, fatal-mask policy, default formatting/output, test-message expectations, and `g_print`/`g_printerr`.
- Important symbols: internal domain/handler lists (`GLogDomain`, `GLogHandler`), `g_log{,v}`, `g_log_set_handler/remove_handler`, `g_log_set_{always_,}fatal`, `g_log_default_handler`, `_g_log_fallback_handler`, `g_test_expect_message`, and print handler setters.
- Dependencies span much of core GLib: charset conversion, environment lookup, strings, patterns, threads/private storage, formatting helpers, test utilities, and platform-specific Windows behavior. Locking uses `g_messages_lock`; recursion depth is tracked with thread-local `GPrivate`.
- Integration role: this is the process-wide dispatch and formatting layer behind public macros such as `g_error`, `g_warning`, `g_message`, `g_debug`, and the `g_return_*` diagnostics declared in `gmessages.h`.
- Risks: global handler/domain state is mutable and process-wide; misconfigured handlers can affect unrelated code. Fatal handling is subtle: recursion switches to `_g_log_fallback_handler`, test fatal handlers can suppress some non-error aborts, and Windows has special “keep fatal message” buffering.
- Study notes: `g_logv()` is the center of control flow. It formats once, checks expected test messages, resolves the effective handler and fatal mask under lock, invokes the handler outside the lock, and then performs fatal termination logic. `g_log_default_handler()` filters `INFO`/`DEBUG` using `G_MESSAGES_DEBUG` and prefixes selected levels using `g_log_msg_prefix`.

## `sources/pkg-config/glib/glib/gmessages.h`
- Declares the public logging, printing, and assertion/reporting API plus the convenience macros most GLib code uses.
- Important symbols: `GLogLevelFlags`, `GLogFunc`, `g_log*` APIs, default handler setters, `_g_log_fallback_handler`, `g_print/g_printerr`, and the macro families `g_error`, `g_warning`, `g_message`, `g_debug`, `g_return_*`, `g_warn_if_*`.
- Dependencies are only core GLib types/macros and stdarg support, but this header heavily shapes behavior through preprocessor logic for varargs support and disabled checks.
- Integration role: it is both ABI and policy surface. The macros expand into `g_log`/`g_logv` calls and encode compile-time differences for GNU/ISO varargs and `G_DISABLE_CHECKS`.
- Risks: `g_error` is intentionally non-returning via an infinite loop after logging, so callers must treat it as fatal. The `g_return_*` family is for programmer bugs only; when checks are compiled out, any side effects in expressions disappear.
- Study notes: the distinction between `G_LOG_FLAG_*` and `G_LOG_LEVEL_*` matters. Public code typically sees only the macros, but handler installation must include fatal/recursion flags explicitly if those cases should be intercepted.

## `sources/pkg-config/glib/glib/gmirroringtable.h`
- Generated Unicode bidi-mirroring lookup table, mapping code points to mirror deltas and mirrored code points.
- Important symbols: compressed tables `MirLev0`..`MirLev3`, `GLIB_GET_MIRRORING_DELTA(x)`, and `GLIB_GET_MIRRORING(x)`.
- Dependencies are purely compile-time integer types/macros; there is no function code here. The header documents generator provenance and table packing characteristics.
- Integration role: this is binary-tooling/data infrastructure for Unicode text handling elsewhere in GLib. The macro performs a four-level indexed lookup for BMP code points and returns zero delta for `>= 0x10000`.
- Risks: generated data is opaque and hard to audit manually; correctness depends entirely on the generator pipeline and Unicode source data. Non-BMP code points are explicitly unsupported by the visible macro path.
- Study notes: the table is aggressively deduplicated, with named offsets like `MirLev3_22A8`; understanding usage is mostly about the access macro rather than the raw arrays.

## `sources/pkg-config/glib/glib/gnode.c`
- Implements GLib’s mutable N-ary tree container `GNode`: allocation, insertion/unlinking, copy/deep-copy, traversal, search, sibling/child accessors, and structural queries.
- Important symbols: `g_node_new/destroy/unlink`, `g_node_insert*`, `g_node_copy{,_deep}`, `g_node_traverse`, `g_node_find`, `g_node_n_nodes`, `g_node_reverse_children`, and the internal traversal helpers for pre/post/in/level order.
- Dependencies are small: slice allocation for node storage and `g_return_*`/test macros for contract checks. Data payload ownership is external except when caller supplies a `GCopyFunc` to deep-copy.
- Integration role: this is a general-purpose container implementation sitting above `gmem`/`gslice`. Public APIs in `gnode.h` mostly forward directly into these list-manipulating primitives.
- Risks: tree integrity assumes callers only insert root nodes (`G_NODE_IS_ROOT(node)` precondition). Traversal is recursive, so very deep trees can hit stack limits. “In-order” traversal is defined for N-ary trees by visiting first child, node, then remaining children, which may surprise consumers expecting binary-tree semantics.
- Study notes: children are stored as a doubly linked sibling list from `node->children`. Many operations are O(number of siblings) or fully recursive; there is no cached child count or height.

## `sources/pkg-config/glib/glib/gnode.h`
- Public declaration header for the `GNode` N-ary tree API.
- Important symbols: `GNode`, `GTraverseFlags`, `GTraverseType`, callback typedefs, `G_NODE_IS_ROOT`, `G_NODE_IS_LEAF`, insertion/access/traversal APIs, and convenience macros like `g_node_append_data`.
- Dependencies are minimal and deliberate: it includes `gmem.h`, so allocation idioms and ownership conventions align with the rest of GLib.
- Integration role: defines the stable structural layout of `struct _GNode`, so this is ABI-relevant. The implementation in `gnode.c` operates directly on this exposed struct.
- Risks: because the struct is public, callers can mutate links manually and break invariants; the safety net is only the runtime checks in API entry points. Macros like `g_node_prev_sibling` are raw field accessors.
- Study notes: the header shows the container is intrusive only in its own node links; payloads are opaque `gpointer`. Convenience macros are thin wrappers around `g_node_new` plus insertion helpers.

## `sources/pkg-config/glib/glib/gnulib/Makefile.am`
- Automake fragment for building the private `libgnulib.la` support library bundled under GLib.
- Important configuration: `AM_CPPFLAGS` inject `$(glib_INCLUDES)`, `-DG_LOG_DOMAIN="GLib"`, debug flags, `-DG_DISABLE_DEPRECATED`, and `-DGLIB_COMPILATION`. `libgnulib_la_CFLAGS` uses hidden visibility.
- Integration role: assembles gnulib-derived printf support sources into a non-installed library used internally by GLib.
- Risks: this build recipe assumes the surrounding GLib build system variables from `glib.mk`; on its own it is not portable. Hidden visibility means these helpers are meant to stay private.
- Study notes: the listed sources make it clear this sublibrary is focused on printf parsing/formatting support rather than general gnulib import.

## `sources/pkg-config/glib/glib/gnulib/asnprintf.c`
- Thin wrapper implementing `asnprintf()` by forwarding variadic arguments to `vasnprintf()`.
- Important symbols: `asnprintf`, `va_list`, and the included spec header `vasnprintf.h`.
- Dependencies come through `g-gnulib.h`, which rewrites namespace and allocator behavior for gnulib code inside GLib.
- Integration role: part of the internal printf support library declared in `Makefile.am`; it provides the varargs front-end matching gnulib’s API shape.
- Risks: none visible beyond whatever `vasnprintf()` does; this file is a simple adapter.
- Study notes: because of `g-gnulib.h`, the exported symbol is actually namespaced privately at compile time.

## `sources/pkg-config/glib/glib/gnulib/g-gnulib.h`
- Compatibility shim that adapts imported gnulib sources to GLib conventions.
- Important configuration: private symbol renaming (`asnprintf` -> `_g_gnulib_asnprintf`, etc.), allocator redirection (`malloc/realloc/free` -> `g_malloc/g_realloc/g_free`), and `HAVE_SNPRINTF` normalization based on `HAVE_C99_SNPRINTF`.
- Dependencies include `config.h`, `<stdlib.h>`, and the full `glib/glib.h` umbrella, making gnulib code consume GLib types and allocation semantics.
- Integration role: this header is the boundary layer allowing bundled gnulib printf code to coexist inside GLib without symbol collisions or allocator mismatches.
- Risks: macro replacement is broad and invasive; included order matters. Any gnulib source expecting raw libc allocation semantics instead gets GLib’s fatal-on-OOM behavior.
- Study notes: the missing conventional `#define __G_GNULIB_H__` after the include guard `#ifndef` is notable in the visible snippet; if not present elsewhere, repeated inclusion protection would be broken.

## `sources/pkg-config/glib/glib/gnulib/printf-args.c`
- Implements gnulib’s argument materialization step for parsed printf formats, unpacking a `va_list` into a typed `arguments` array.
- Important symbols: `printf_fetchargs`, `arguments`, `argument`, and the `TYPE_*` discriminator cases covering integer widths, floating-point, strings, pointers, and `%n` count-pointer variants.
- Dependencies are `g-gnulib.h` plus `printf-args.h`; the actual type definitions and parse results come from those headers, not visible here.
- Integration role: this is a core support routine for the internal printf parser/formatter stack built in `libgnulib.la`. It bridges parsed conversion metadata to concrete argument values for later formatting.
- Risks: correctness depends on exact agreement between parser-produced `TYPE_*` tags and the `va_arg` extraction types here; any mismatch is undefined behavior. Platform-specific branches for `long long`, `__int64`, `wint_t`, and `wchar_t` are especially ABI-sensitive.
- Study notes: the function is intentionally table-driven and returns `-1` on unknown types instead of attempting recovery. It also handles default argument promotions explicitly for small integer and character cases.
