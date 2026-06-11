## `sources/babeltrace/src/plugins/text/pretty/print.c`
- Purpose: core pretty-printer for Babeltrace text output. It formats event headers, timestamps, scope fields, field values, and discarded-items warnings into `pretty->string`, then flushes to `pretty->out`/`stderr`.
- Important symbols/config: `pretty_print_event()`, `pretty_print_discarded_items()`, `pretty_print_init()`, recursive `print_field()`, timestamp helpers (`print_timestamp_wall()`, `print_timestamp_cycles()`), enum/bit-array printers, and global color buffers initialized from `bt_common_color_*()`. Behavior is heavily gated by `pretty->options` flags such as header names, delta, timestamp mode, enum flags, scope names, GMT/date output, and colors.
- Dependencies: Babeltrace field/message/clock APIs, GLib `GString`/arrays, time conversion wrappers, UUID formatting, and `pretty_component` state from `pretty.h` (depth, last timestamps, enum label scratch arrays, MIP version, output stream).
- Integration role: terminal-facing renderer for text plugin output; it is the place where abstract trace model objects become user-visible textual diagnostics and event lines.
- Risks: many branches assume specific field-class invariants; unknown field classes abort. `print_escape_string()` is `O(n^2)` because it calls `strlen()` in the loop. Several error paths only print warnings to `stderr`/`TODO` comments instead of structured logging. Signed enum label lookup stores signed bounds in `uint64_t` locals, which is worth auditing for negative-range correctness.
- Study notes: follow call flow `pretty_print_event()` -> header/scope printers -> `print_field()`. The enum path has two modes: direct mapping labels, then fallback bit-flag decomposition when `print_enum_flags` is enabled.

## `sources/babeltrace/src/plugins/utils/counter/counter.c`
- Purpose: sink component that counts incoming message types and periodically prints totals to stdout.
- Important symbols/config: `counter_init()`, `counter_graph_is_configured()`, `counter_consume()`, `counter_finalize()`, `get_total_count()`, `print_count()`, `try_print_count()`. Params are `step` (default `10000`) and `hide-zero`.
- Dependencies: Babeltrace sink component lifecycle/message iterator APIs, param validation helpers, GLib allocation, logging macros, and `struct counter` from `counter.h`.
- Integration role: lightweight observability/debug sink for trace graphs; consumes upstream messages and never forwards them.
- Risks: output is plain `printf()` to stdout, so embedding contexts must tolerate side effects. `try_print_count()` resets `at` to `0` rather than subtracting `step`, so very large batches coarsen cadence. `counter_finalize()` duplicates cleanup logic instead of using `destroy_private_counter_data()`.
- Study notes: supported MIP versions are `[0,1]`; unknown message types fall into `other`, making it somewhat future-proof but lossy.

## `sources/babeltrace/src/plugins/utils/counter/counter.h`
- Purpose: declares the counter sink’s private state and exported lifecycle hooks.
- Important symbols/config: `struct counter` holds upstream iterator, per-message-type counters, periodic-print state (`last_printed_total`, `at`, `step`), `hide_zero`, logging level, and self-component pointer.
- Dependencies: GLib, Babeltrace public headers, C ABI compatibility guards.
- Integration role: shared contract between plugin registration and `counter.c`.
- Risks: state layout is public within the plugin subtree, so internal coupling is tight; no encapsulation around counter fields.
- Study notes: message categories here mirror the `switch` in `counter_consume()`, so header and implementation must stay synchronized when new tracked types are added.

## `sources/babeltrace/src/plugins/utils/dummy/dummy.c`
- Purpose: minimal sink component that consumes and discards all messages.
- Important symbols/config: `dummy_init()`, `dummy_graph_is_configured()`, `dummy_consume()`, `dummy_finalize()`, trivial empty parameter schema.
- Dependencies: Babeltrace sink/message iterator APIs, param validation, GLib, logging macros, `struct dummy` from `dummy.h`.
- Integration role: no-op graph terminator useful for benchmarking, plumbing tests, or intentionally draining pipelines without extra behavior.
- Risks: like `counter`, it owns message refs and must release everything from `bt_message_iterator_next()`. No custom error recovery; upstream iterator errors are only appended to current-thread error.
- Study notes: very small reference implementation for a sink component lifecycle.

## `sources/babeltrace/src/plugins/utils/dummy/dummy.h`
- Purpose: declares the dummy sink’s one-field private state and exported hooks.
- Important symbols/config: `struct dummy { bt_message_iterator *msg_iter; }` plus supported-MIP/init/finalize/configured/consume prototypes.
- Dependencies: GLib, Babeltrace headers.
- Integration role: ABI boundary for the C sink implementation and plugin registration.
- Risks: none beyond tight coupling to implementation.
- Study notes: useful as the simplest pattern for Babeltrace sink declarations.

## `sources/babeltrace/src/plugins/utils/muxer/comp.cpp`
- Purpose: C++ filter component front-end for the muxer plugin; sets up ports and rejects parameters.
- Important symbols/config: `bt2mux::Comp`, constructor, `_getSupportedMipVersions()`, `_inputPortConnected()`, `_addAvailInputPort()`. It always adds one spare input port and one `"out"` port.
- Dependencies: Babeltrace C++ wrapper (`UserFilterComponent`), `fmt`, logging macros, `MsgIter`.
- Integration role: component-class object that manages dynamic fan-in topology; actual ordering logic lives in `MsgIter`.
- Risks: no parameters are allowed, so any future config extension is a breaking change unless constructor logic changes. Port naming is positional (`in0`, `in1`, ...), so any external logic should not assume stable semantic names.
- Study notes: design pattern is “always keep one unconnected input port available”; connection callback grows capacity.

## `sources/babeltrace/src/plugins/utils/muxer/comp.hpp`
- Purpose: declares muxer filter component class.
- Important symbols/config: final class `Comp` inheriting `bt2::UserFilterComponent<Comp, MsgIter>`, with `_getSupportedMipVersions`, `_inputPortConnected`, `_addAvailInputPort`.
- Dependencies: `msg-iter.hpp` and Babeltrace C++ component framework.
- Integration role: ties component lifecycle to `MsgIter` type at compile time.
- Risks: `MsgIter` is a friend, so iterator and component internals are intentionally coupled.
- Study notes: header is thin; most semantics are in constructor and message iterator implementation.

## `sources/babeltrace/src/plugins/utils/muxer/msg-iter.cpp`
- Purpose: implements the muxer’s output iterator, merging multiple upstream iterators into one ordered stream.
- Important symbols/config: constructor builds one `UpstreamMsgIter` per connected input and sets `canSeekForward`; `_next()` drains a priority heap of current upstream messages; `_ensureFullHeap()` reloads iterators that temporarily left the heap; `_canSeekBeginning()`/`_seekBeginning()` coordinate seek support; `_validateMsgClkCls()` enforces cross-stream clock-correlation rules.
- Dependencies: Babeltrace C++ wrappers, GLib branch hints, `fmt`, `plugins/common/muxing/muxing.hpp`, clock-correlation validator, `UpstreamMsgIter`.
- Integration role: core muxing algorithm for `flt.utils.muxer`, deciding global order and surfacing clock incompatibility as `bt2::Error`.
- Risks: ordering falls back to `common_muxing_compare_messages()` when timestamps are absent/equal, so semantics depend on that external comparator. `_next()` rethrows `TryAgain` after moving an iterator to reload state, so callers must tolerate partial progress semantics. Clock-class validation only runs on stream-beginning and inactivity messages, relying on stream-wide invariants.
- Study notes: heap comparator defines “greatest” as oldest message to match `PrioHeap::top()`. Read together with `upstream-msg-iter.*` for lifecycle guarantees.

## `sources/babeltrace/src/plugins/utils/muxer/msg-iter.hpp`
- Purpose: declares muxer message iterator state and helper comparator.
- Important symbols/config: `_HeapComparator`, `_mUpstreamMsgIters`, `_mHeap`, `_mUpstreamMsgItersToReload`, `_mClkCorrValidator`, and private overrides `_next()`, `_seekBeginning()`, `_canSeekBeginning()`.
- Dependencies: Babeltrace C++ iterator/config wrappers, priority heap helper, muxing comparator, clock-correlation validator, `UpstreamMsgIter`.
- Integration role: central in-memory model for muxing state machine.
- Risks: multiple containers point at the same owned `UpstreamMsgIter` objects, so invariants about membership and reload state matter.
- Study notes: comments are strong here; they document ownership/state partitioning clearly.

## `sources/babeltrace/src/plugins/utils/muxer/upstream-msg-iter.cpp`
- Purpose: wraps one upstream Babeltrace message iterator, batching upstream arrays and exposing one current message plus cached timestamp.
- Important symbols/config: constructor, `reload()`, `_tryGetNewMsgs()`, `seekBeginning()`, `canSeekBeginning()`, `canSeekForward()`, and local `msgCs()` helper that extracts the relevant clock snapshot depending on message type.
- Dependencies: Babeltrace C++ wrappers, optional borrowed-object helper, `fmt`, GLib hints, logger support.
- Integration role: normalization layer between raw upstream iterator batches and muxer heap logic.
- Risks: unknown/new message types in `msgCs()` abort. Timestamp caching depends on `nsFromOrigin()` being valid for each supported snapshot source. `reload()` requires strict `discard()` discipline, enforced only by debug assertions.
- Study notes: the wrapper deliberately defers first `next()` call until `reload()` to avoid constructor exceptions.

## `sources/babeltrace/src/plugins/utils/muxer/upstream-msg-iter.hpp`
- Purpose: declares the upstream-iterator wrapper API and invariants.
- Important symbols/config: `ReloadStatus`, `msg()`, `msgTs()`, `discard()`, `reload()`, `seekBeginning()`, storage for optional current batch and timestamp, debug-only `_mDiscardRequired`.
- Dependencies: message-array/message-iterator C++ wrappers, logger, `<optional>`, `<memory>`.
- Integration role: small state machine consumed by `MsgIter`.
- Risks: public methods are correctness-sensitive; callers must obey the documented sequencing around `discard()`, `reload()`, and `seekBeginning()`.
- Study notes: header comments are effectively the contract for muxer correctness.

## `sources/babeltrace/src/plugins/utils/plugin.cpp`
- Purpose: registers the `utils` plugin and its component classes.
- Important symbols/config: plugin metadata macros plus registrations for `dummy`, `counter`, `trimmer`, and C++ `muxer`.
- Dependencies: Babeltrace plugin-dev C and C++ registration macros, component headers.
- Integration role: plugin entrypoint tying separately implemented components into a loadable Babeltrace plugin.
- Risks: registration strings/manual-page references must stay aligned with actual component behavior; missing files are outside this prompt, so only registered surface is visible here.
- Study notes: mixed C and C++ components coexist in one plugin via `BT_CPP_PLUGIN_FILTER_COMPONENT_CLASS`.

## `sources/babeltrace/src/plugins/utils/trimmer/trimmer.c`
- Purpose: time-range filter that seeks to a begin bound, passes messages within bounds, and synthesizes/adjusts end-of-stream-related messages when truncation occurs.
- Important symbols/config: component state (`trimmer_comp`), iterator state machine (`TRIMMER_ITERATOR_STATE_*`), bound parsing (`set_bound_from_str()`, `set_bound_from_param()`), initialization/validation, message-time extraction (`get_msg_ns_from_origin()`), per-stream tracking (`trimmer_iterator_stream_state`), trimming engine (`state_trim()`, `handle_message()`, `end_iterator_streams()`).
- Dependencies: Babeltrace filter/message iterator APIs, GLib queues/hash tables/regex, time helpers, param validation, clock conversion utility `bt_common_clock_value_from_ns_from_origin()`.
- Integration role: semantic time-window reducer for graphs; it both seeks upstream and edits message stream boundaries so downstream sees a coherent truncated trace.
- Risks: support is intentionally limited to streams with default clock classes and, for several message types, mandatory known clock snapshots; unsupported streams fail hard. Time parsing notes explicitly say overflow checks are TODO. `set_bound_from_str()` frees `match_info` unconditionally even though it is not initialized before the first regex attempt, which is worth auditing. State logic is intricate around synthesized packet/stream end messages and per-stream packet ownership.
- Study notes: this file is two subsystems: parameter parsing/bound resolution, then iterator-driven trimming. The iterator may derive missing date parts from the first timestamped upstream message before seeking.

## `sources/babeltrace/src/plugins/utils/trimmer/trimmer.h`
- Purpose: declares the trimmer filter/component and iterator hooks.
- Important symbols/config: supported-MIP/init/finalize and message-iterator init/next/finalize prototypes.
- Dependencies: Babeltrace public C API and C++ guards.
- Integration role: public C interface consumed by plugin registration.
- Risks: none beyond coupling to `trimmer.c`.
- Study notes: all substantial state is intentionally private to the `.c` file.

## `sources/babeltrace/src/py-common/py-common.cpp`
- Purpose: shared Python/C++ helpers for formatting Python exceptions/tracebacks and converting Python string lists.
- Important symbols/config: `py_str_list_to_gstring()`, `bt_py_common_format_tb()`, `bt_py_common_format_exception()`, `bt_py_common_format_current_exception()`, and `btPyStrListToVector()`.
- Dependencies: CPython C API, GLib `GString`, Babeltrace logging/assert macros, C/C++ shared headers.
- Integration role: common bridge used when native code needs user-readable Python error text or light list conversion.
- Risks: returned `const char *` values from `btPyStrListToVector()` borrow Python string storage, so caller must ensure Python objects outlive the vector’s use. Error formatting helpers depend on the standard `traceback` module and may log/print nested Python errors if formatting itself fails.
- Study notes: `bt_py_common_format_current_exception()` preserves the Python error indicator by fetch/normalize/restore, which is important for callers that want diagnostics without altering interpreter state.

## `sources/babeltrace/src/py-common/py-common.h`
- Purpose: C header for Python exception-formatting helpers.
- Important symbols/config: declarations for traceback formatting, exception formatting with optional chaining, and current-exception formatting.
- Dependencies: `Python.h`, GLib, `stdbool.h`.
- Integration role: used by C code such as the Python plugin provider.
- Risks: caller owns returned `GString *`; memory/lifetime expectations are only documented in comments.
- Study notes: comments precisely define no-trailing-newline behavior and error-indicator preservation.

## `sources/babeltrace/src/py-common/py-common.hpp`
- Purpose: C++ header exposing Python string-list to `std::vector<const char *>` conversion.
- Important symbols/config: `btPyStrListToVector(PyObject *py_str_list)`.
- Dependencies: `Python.h`, `<vector>`.
- Integration role: lightweight C++-side convenience API parallel to the C helpers.
- Risks: header comment says “resulting array must be freed by caller”, but the function actually returns a value-owning `std::vector`; only the pointed-to strings are borrowed. The comment is stale/misleading.
- Study notes: review any callers for object-lifetime assumptions around borrowed UTF-8 pointers.

## `sources/babeltrace/src/python-plugin-provider/python-plugin-provider.c`
- Purpose: lazy Python plugin loader/provider for Babeltrace, including Python interpreter bootstrap and translation from Python plugin metadata objects to native `bt_plugin` objects.
- Important symbols/config: global `python_state`, `init_python()`, `fini_python()` destructor, traceback logging helpers, `bt_plugin_from_python_plugin_info()`, and exported `bt_plugin_python_create_all_from_file()`. File eligibility is restricted by `bt_plugin_*.py`; env var `LIBBABELTRACE2_DISABLE_PYTHON_PLUGINS=1` disables support.
- Dependencies: CPython C API, `py-common`, GLib, dynamic loader APIs on ELF (`dladdr`/`dlopen` promotion of libpython to `RTLD_GLOBAL`), Babeltrace plugin internals/error logging.
- Integration role: discovery backend that lets the native library treat Python-authored plugins as first-class Babeltrace plugins.
- Risks: large amount of Python/C boundary validation and refcount handling; failures can downgrade Python support globally for the process (`PYTHON_STATE_CANNOT_INITIALIZE`). Destructor finalizes Python only if this code initialized it, which avoids clobbering an externally managed interpreter but makes lifecycle subtle. On bad metadata, behavior depends on `fail_on_load_error`.
- Study notes: metadata contract expected from `bt2.py_plugin._try_load_plugin_module()` is explicit in code: attributes `name`, `author`, `description`, `license`, `version`, and `comp_class_addrs`.

## `sources/babeltrace/src/python-plugin-provider/python-plugin-provider.h`
- Purpose: exported declaration for Python-plugin file loading.
- Important symbols/config: `bt_plugin_python_create_all_from_file(const char *path, bool fail_on_load_error, struct bt_plugin_set **plugin_set_out)`.
- Dependencies: Babeltrace public headers, `stdbool.h`.
- Integration role: provider API surface for the rest of the library/plugin discovery code.
- Risks: interface exposes plugin discovery by file only; status semantics are integer/Babeltrace-style rather than richer typed errors.
- Study notes: success returns a plugin set, not a single plugin, although current implementation creates at most one plugin per file.

## `sources/babeltrace/src/string-format/format-error.c`
- Purpose: formats `bt_error` and `bt_error_cause` objects into colored, folded human-readable strings.
- Important symbols/config: `format_bt_error_cause()` prints actor identity, source file/line, and folded message; `format_bt_error()` walks causes in reverse and prefixes with `ERROR`/`CAUSED BY`.
- Dependencies: Babeltrace error APIs, GLib `GString`, common color/folding helpers, plugin/component-class name formatter.
- Integration role: canonical string rendering path for multi-cause Babeltrace errors, likely reused by CLI and bindings.
- Risks: assumes every error has at least one cause; unknown actor types abort. Folding failure falls back to raw message, so formatting degrades gracefully but inconsistently.
- Study notes: ordering is intentionally reversed so deepest/root cause appears last, matching the “caused by” narrative.

## `sources/babeltrace/src/string-format/format-error.h`
- Purpose: declarations for error-string formatting helpers.
- Important symbols/config: `format_bt_error_cause()` and `format_bt_error()`, both taking column width, logging level, and color mode.
- Dependencies: Babeltrace headers, common headers, GLib.
- Integration role: reusable formatting interface across the codebase.
- Risks: callers must free returned `gchar *`.
- Study notes: header exposes only formatting, not logging/output.

## `sources/babeltrace/src/string-format/format-plugin-comp-cls-name.c`
- Purpose: formats a plugin/component-class identifier as a shell-quoted, colorized string like `'filter.plugin.class'`.
- Important symbols/config: `component_type_str()` and `format_plugin_comp_cls_opt()`. Plugin name is optional; component class name is required and shell-quoted.
- Dependencies: GLib `GString`, common color and shell-quoting helpers, logging macros.
- Integration role: shared presentation helper used by error formatting and likely other diagnostics.
- Risks: returns `NULL` on allocation/quoting failure with little context; callers must handle that. Output is presentation-oriented, not a stable machine format.
- Study notes: the quoting helper suggests these strings are meant to be copyable into shell/CLI contexts.

## `sources/babeltrace/src/string-format/format-plugin-comp-cls-name.h`
- Purpose: declaration for plugin/component-class name formatting helper.
- Important symbols/config: `format_plugin_comp_cls_opt(plugin_name, comp_cls_name, type, use_colors)`.
- Dependencies: Babeltrace/common headers, GLib.
- Integration role: shared formatter API for human-readable component identity strings.
- Risks: ownership of returned `gchar *` is implicit; callers must free it.
- Study notes: no C++ guards here, unlike many other headers, but the visible declaration is still C-compatible.
