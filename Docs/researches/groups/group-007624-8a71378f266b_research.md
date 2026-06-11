## `sources/pkg-config/glib/glib/gtimer.c`
- Implements GLib’s timer/time helpers: opaque `GTimer` lifecycle, elapsed-time measurement, microsecond sleep, `GTimeVal` arithmetic, and ISO 8601 parse/format helpers.
- Important symbols: internal `struct _GTimer { guint64 start, end; guint active:1; }`, `g_timer_*()`, `g_usleep()`, `g_time_val_add()`, `g_time_val_from_iso8601()`, `g_time_val_to_iso8601()`, and static `mktime_utc()`.
- Dependencies are mostly GLib runtime primitives plus platform clocks: `g_get_monotonic_time()` from `gmain.h`, allocation/strings from `gmem.h` and `gstrfuncs.h`, validation macros from `gtestutils.h`, and `nanosleep()`/`Sleep()`/`timegm()`/`gmtime_r()` from libc or Win32.
- Integration role: this is the portability layer that turns platform timing and timezone-sensitive libc APIs into GLib-stable APIs; elapsed timer logic uses monotonic time to avoid wall-clock jumps.
- Risks: `g_usleep()` on Windows truncates to milliseconds; `g_time_val_from_iso8601()` returns `TRUE` for a date-only string before visibly assigning `time_->tv_sec`; `mktime_utc()` fallback hardcodes simple leap-year math; negative `g_time_val_add()` negates `microseconds`, which is risky at the minimum `glong`.
- Study notes: `g_timer_continue()` preserves paused elapsed time by shifting `start`; the ISO parser accepts both punctuated and compact forms and optional fractional seconds/timezone suffixes.

## `sources/pkg-config/glib/glib/gtimer.h`
- Public header for timer/time-value APIs; defines the opaque `GTimer` type and exposes the time utility entry points implemented in `gtimer.c`.
- Important symbols: `GTimer`, `G_USEC_PER_SEC`, `g_timer_new/destroy/start/stop/reset/continue/elapsed`, `g_usleep`, `g_time_val_add`, `g_time_val_from_iso8601`, `g_time_val_to_iso8601`.
- Dependencies: `<glib/gtypes.h>` for `gulong`, `gdouble`, `GTimeVal`, `gboolean`, and direct-include gating via `__GLIB_H_INSIDE__`/`GLIB_COMPILATION`.
- Integration role: ABI boundary for timing services used across GLib consumers; `GLIB_AVAILABLE_IN_ALL` marks API visibility/stability and `G_GNUC_MALLOC` documents ownership on the ISO formatter.
- Risks/study notes: the header still exposes `GTimeVal`-based APIs, so older ABI shapes remain part of the surface; `microseconds` out-param on `g_timer_elapsed()` is intentionally awkward because the implementation computes seconds from a single microsecond counter.

## `sources/pkg-config/glib/glib/gtimezone.c`
- Implements `GTimeZone`: construction, refcounting, timezone-data parsing, interval lookup, and accessors for offset/abbreviation/DST state.
- Important symbols/configuration: `struct _GTimeZone` (`name`, `GArray *t_info`, `GArray *transitions`, `ref_count`), parser helpers for RFC3339/POSIX/Windows formats, `zone_info_unix()`, `init_zone_from_iana_info()`, `init_zone_from_rules()`, `g_time_zone_new*()`, `g_time_zone_find_interval()`, `g_time_zone_adjust_time()`, and the global cache guarded by `G_LOCK_DEFINE_STATIC(time_zones)`.
- Dependencies span multiple GLib subsystems: `GArray`, `GHashTable`, `GBytes`, `GMappedFile`, atomics/locks, `GDate`, plus Unix zoneinfo files or Windows registry/`TIME_ZONE_INFORMATION`. Endian conversion helpers rely on `gtypes.h` macros.
- Integration role: this is the core timezone engine behind `GDateTime`-style local/UTC conversion. It normalizes three data sources: constant offsets, POSIX/Windows rule descriptions, and binary IANA TZif files.
- Risks: interval lookup is linear over transitions (`TODO` notes binary search), so large historical zones cost O(n); TZif parsing uses `g_assert()` assumptions on counts and format layout; POSIX parsing only accepts alphabetic zone names and a subset of syntax; cache lifetime/refcount logic is concurrency-sensitive and carefully CAS-based in `g_time_zone_unref()`.
- Study notes: the structure behaves like a threaded interval table, not a rule interpreter at lookup time. `interval 0` is special: for IANA data it falls back to the first non-DST `TransitionInfo`, matching the comment’s interpretation of tzfile semantics.

## `sources/pkg-config/glib/glib/gtimezone.h`
- Public API for immutable, refcounted time zone objects and interval queries.
- Important symbols: opaque `GTimeZone`, enum `GTimeType` (`STANDARD`, `DAYLIGHT`, `UNIVERSAL`), constructors (`g_time_zone_new`, `_utc`, `_local`), ref management, interval find/adjust functions, and read-only accessors (`get_abbreviation`, `get_offset`, `is_dst`).
- Dependencies: `<glib/gtypes.h>` for scalar types and public export macros; include gate prevents direct inclusion outside `<glib.h>`.
- Integration role: defines the user-visible contract for converting between UTC/local timestamps and interval metadata, with interval IDs returned as opaque integers from the lookup functions.
- Risks/study notes: callers must treat interval indices as zone-specific and ephemeral; the API exposes DST disambiguation explicitly via `GTimeType`, which matters around fallback transitions.

## `sources/pkg-config/glib/glib/gtrashstack.c`
- Translation unit whose main job is to emit the inline `GTrashStack` implementation by defining `G_IMPLEMENT_INLINES` and `__G_TRASH_STACK_C__` before including the header.
- Important symbols/configuration: no standalone functions are written here; the effective implementation comes from `gtrashstack.h` under the inline-control macros.
- Dependencies: only `config.h` and `gtrashstack.h`; all behavior is header-driven.
- Integration role: preserves a C file for ABI/build-system purposes while keeping the actual operations inlineable for performance.
- Risks/study notes: behavior is entirely coupled to preprocessor configuration; if `G_CAN_INLINE` semantics change, this file is the fallback compilation path that ensures code generation still happens.

## `sources/pkg-config/glib/glib/gtrashstack.h`
- Declares and conditionally defines a minimal intrusive free-list stack used to recycle memory chunks without extra allocation overhead.
- Important symbols: `struct _GTrashStack { GTrashStack *next; }`, inline APIs `g_trash_stack_push/pop/peek/height`.
- Dependencies: `<glib/gutils.h>` and GLib inline macros; callers provide storage, and each pushed chunk must be large enough to hold a `gpointer`.
- Integration role: low-level memory-management helper for slab/pool style code; it overlays bookkeeping onto caller-owned memory rather than allocating separate nodes.
- Risks: intrusive design means pushed memory is mutated in-place; no synchronization is provided; using objects smaller than a pointer or with incompatible alignment corrupts memory; `pop()` nulls `next`, which is helpful for debugging but not a safety boundary.
- Study notes: `leftover` implementation is deliberately O(1) except `g_trash_stack_height()`, which is O(n). The closing include-guard comment says `__G_UTILS_H__`, but the actual guard macro is `__G_TRASH_STACK_H__`.

## `sources/pkg-config/glib/glib/gtree.c`
- Implements `GTree`, a balanced binary search tree with sorted traversal, lookup, insertion/replacement, removal/steal, and refcounted lifetime management.
- Important symbols/configuration: `struct _GTree`, internal `GTreeNode`, `MAX_GTREE_HEIGHT 40`, public APIs `g_tree_new*`, `g_tree_insert/replace/remove/steal/lookup/foreach/search/height/nnodes`, and core internals `g_tree_insert_internal()`, `g_tree_remove_internal()`, `g_tree_node_balance()`, `g_tree_node_rotate_left/right()`.
- Dependencies: `gtree.h` for public types, `gatomic.h` for thread-safe refcounting, `gslice.h` for node/tree allocation, and GLib assertion/return macros.
- Integration role: provides a reusable ordered map/set primitive for GLib users. The implementation is an AVL-style tree augmented with threaded predecessor/successor links via `left_child`/`right_child`, enabling efficient in-order traversal without recursion or a stack.
- Risks: correctness depends on subtle thread-link maintenance and balance propagation, especially in `g_tree_remove_internal()`; `MAX_GTREE_HEIGHT` is a fixed stack bound tied to balancing invariants; `g_tree_foreach()` documentation forbids mutation during iteration; `g_tree_destroy()` removes all entries before `unref()`, which is safe but makes destruction semantics depend on emptying first.
- Study notes: `g_tree_height()` does not recursively measure height; it derives it from AVL balances along the left spine, so it assumes the balance fields are trustworthy. Duplicate-key behavior differs between `insert` and `replace` only in which key object is retained/destroyed.

## `sources/pkg-config/glib/glib/gtree.h`
- Public header for the balanced-tree API.
- Important symbols: opaque `GTree`, callback typedef `GTraverseFunc`, constructors with optional compare data and destroy hooks, ref/unref, mutation/query APIs, deprecated `g_tree_traverse()`, and metadata queries `g_tree_height()`/`g_tree_nnodes()`.
- Dependencies: `<glib/gnode.h>` for `GTraverseType` and base GLib types/macros.
- Integration role: defines the container contract: caller-supplied ordering via `GCompareFunc`/`GCompareDataFunc`, optional ownership via destroy notifiers, and traversal/search hooks.
- Risks/study notes: the header does not expose any iterator object; traversal is callback-based only, and mutation rules are documented rather than enforced. `g_tree_traverse()` is deprecated because structural traversal order is less meaningful than sorted-order iteration.

## `sources/pkg-config/glib/glib/gtypes.h`
- Foundational GLib type/ABI header: scalar typedefs, callback typedefs, endian conversion macros, floating-point bit-layout unions, and `GTimeVal`.
- Important symbols/configuration: `gchar/gint/gboolean/gpointer/...`, callback types like `GCompareFunc`, `GDestroyNotify`, `GHashFunc`, numeric min/max macros, byte-order constants and swap macros, `g_ntohl`/`g_htons`, `GFloatIEEE754`/`GDoubleIEEE754`, `struct _GTimeVal`, and `GLIB_VAR` export rules.
- Dependencies: generated `glibconfig.h` plus `gmacros.h`, `gversionmacros.h`, and `<time.h>`; many later headers in this manifest depend directly on these definitions.
- Integration role: this is the portability layer that fixes GLib’s public binary types and endian behavior across compilers/architectures. The timezone parser uses its BE conversion macros; timer code uses `GTimeVal`; most container APIs use the function-pointer typedefs.
- Risks: many macros depend on compiler intrinsics or inline asm, so portability is macro-configuration-heavy; `gboolean` is an `int`, not C99 `bool`; `GTimeVal` stores `glong` seconds/useconds, which carries 32-bit/Y2038 sensitivity on some ABIs.
- Study notes: the file mixes API surface and low-level ABI mechanics. Understanding it is key for reading the rest of GLib because most “GLib types” are just aliases/macros defined here.

## `sources/pkg-config/glib/glib/gunibreak.c`
- Implements one exported query, `g_unichar_break_type()`, over generated Unicode line-break property tables.
- Important symbols/configuration: macros `TPROP_PART1`, `TPROP_PART2`, and `PROP` perform compressed two-level table lookup; `g_unichar_break_type(gunichar c)` simply returns `PROP(c)`.
- Dependencies: `gunibreak.h` plus generated table symbols such as `break_property_table_part1`, `break_property_table_part2`, `break_property_data`, `G_UNICODE_MAX_TABLE_INDEX`, and Unicode range macros not shown here.
- Integration role: low-level Unicode property lookup for higher-level text-boundary engines; this file does not implement breaking rules, only property classification.
- Risks/study notes: coverage outside the encoded table ranges falls back to `G_UNICODE_BREAK_UNKNOWN`; correctness depends almost entirely on the generated tables and constants in the unseen header/data, not on logic in this file.
