## `sources/binutils-gdb/gdb/python/py-prettyprint.c`
- Purpose: bridges GDB value printing to Python pretty-printers. It locates a printer, calls `to_string` / `children` / `display_hint`, and formats output into `ui_file`.
- Important symbols: `find_pretty_printer*` search printer lists in objfiles, current progspace, then module-global `gdb.pretty_printers`; `pretty_print_one_value` accepts string, lazy string, `None`, or replacement `gdb.Value`; `print_string_repr` and `print_children` implement formatting policy; `gdbpy_print_options` exports current print options to Python; `printer_object_type` defines `gdb.ValuePrinter`.
- Dependencies: Python C API, `value_print_options`, `common_val_print`, `val_print_string`, objfile/progspace Python wrappers, language printers, `gdbpy_ref<>`, `gdbpy_enter`, and style helpers for error display.
- Integration role: central runtime for Python visualizers used by CLI value printing, varobj/MI visualizers, and Python-side access to active print settings via `gdb.print_options()`.
- Risks: printer search order is policy-critical; errors in any objfile printer list abort search; Python `children` iterators are trusted to yield `(name, value)` tuples and bad user code is only caught at runtime; `print_children` mixes map/array formatting with recursion/depth limits, so off-by-one or summary-mode behavior is easy to regress; `gdbpy_print_options` sets `"deref_refs"` twice.
- Study notes: `gdbpy_current_print_options` is a scoped global used to make nested printing observe the caller’s settings; `display_hint` only affects formatting conventions, not printer selection; lazy strings and replacement values are first-class paths, not error cases.

## `sources/binutils-gdb/gdb/python/py-progspace.c`
- Purpose: exposes `gdb.Progspace` objects to Python, including symbol/executable metadata, per-progspace extension lists, address lookups, and lifecycle events.
- Important symbols: `pspace_object` stores the raw `program_space*` plus Python-managed extension containers (`printers`, `frame_filters`, `frame_unwinders`, `type_printers`, `xmethods`, `missing_file_handlers`); `pspace_to_pspace_object` memoizes wrappers in a progspace registry; `PSPY_REQUIRE_VALID` guards use-after-free; observer callbacks emit executable/new/free progspace events.
- Dependencies: `program_space`, objfiles, symbol/block/SAL lookup APIs, Python event framework, observer subsystem, `gdbpy_dict_wrapper` for `__dict__`.
- Integration role: this is the anchor object for progspace-scoped Python extensions and for Python code that wants address-to-objfile/block/source resolution within a particular program space.
- Risks: wrapper validity depends on registry invalidation via `pspace_deleter`; setters only type-check `list`/`dict`, not element contents; methods such as `block_for_pc` temporarily switch current program space, so hidden global-state coupling matters.
- Study notes: `pretty_printers` here is one leg of pretty-printer lookup in `py-prettyprint.c`; `xmethods` is get-only in this file; `filename` is tolerant of invalid progspace and returns `None`, while several other getters raise on invalid objects.

## `sources/binutils-gdb/gdb/python/py-record-btrace.c`
- Purpose: implements Python access to branch-trace recordings: recorded instructions, function segments, auxiliary/PT data, replay position, and history list behavior.
- Important symbols: `btpy_list_object` models lazily indexed/sliced btrace lists; `btrace_insn_from_recpy_insn` and `btrace_func_from_recpy_func` validate Python record objects against live thread btrace state; `btpy_item_new` distinguishes normal instructions, gaps, and auxiliary entries; `recpy_bt_*` accessors implement most `gdb.Record*` behavior for `RECORD_METHOD_BTRACE`.
- Dependencies: `btrace` iterators/config, thread state, disassembly (`gdb_print_insn`), memory reads, record target control (`target_goto_record*`, `btrace_fetch`, `btrace_clear`), and Python record types declared in `py-record.c`.
- Integration role: this is the concrete backend behind generic `gdb.Record`, `gdb.RecordInstruction`, `gdb.RecordFunctionSegment`, and `gdb.RecordAuxiliary` objects when the active recorder is btrace.
- Risks: objects hold raw `thread_info*` and numeric identities, so later access depends on thread/trace still existing; `recpy_bt_insn_data` creates a `PyBytes` then a memoryview without visibly releasing the intermediate reference; list boundaries use inclusive/exclusive conventions that are subtle (`first`, `last`, `step`, `btpy_list_length`, slice reconstruction); many paths fetch trace lazily, so state can change between object creation and access.
- Study notes: `instruction_history` and `function_call_history` return custom list-like objects, not Python lists; `recpy_call_filter` wires Python `gdb.ptwrite` filtering into `btrace_thread_info`; gap entries are emitted when decode errors exist at an instruction number.

## `sources/binutils-gdb/gdb/python/py-record-btrace.h`
- Purpose: declares the btrace-specific Python record API used by `py-record.c` and other record bindings.
- Important symbols: prototypes for record-level accessors (`recpy_bt_method`, `recpy_bt_format`, history/begin/end/replay/goto/clear) and element-level accessors for instructions, function segments, and auxiliary data.
- Dependencies: only `python-internal.h` here, but semantically tied to `recpy_*` types from `py-record.h`.
- Integration role: separates generic record object dispatch from the btrace implementation file.
- Risks: comments and names are mostly aligned, but header correctness is critical because `py-record.c` dispatches through these declarations without extra abstraction.
- Study notes: this header exposes no structures, only the per-method surface.

## `sources/binutils-gdb/gdb/python/py-record-full.c`
- Purpose: minimal Python adapter for the “full” recording method.
- Important symbols: `recpy_full_method` and `recpy_full_format` both return constant Python strings `"full"`.
- Dependencies: only `py-record-full.h`.
- Integration role: supplies the generic record dispatcher with method/format strings for full recording, but no history/navigation support.
- Risks: feature surface is intentionally tiny; generic dispatch in `py-record.c` raises `NotImplementedError` for most operations when method is `RECORD_METHOD_FULL`.
- Study notes: the file comments still say “btrace instruction history”, which looks like copied boilerplate rather than behavior.

## `sources/binutils-gdb/gdb/python/py-record-full.h`
- Purpose: header for the tiny full-recording Python adapter.
- Important symbols: declarations for `recpy_full_method` and `recpy_full_format`.
- Dependencies: `python-internal.h`.
- Integration role: lets `py-record.c` compile generic dispatch against the full-recording backend.
- Risks: none beyond interface drift; surface is extremely small.
- Study notes: parameter names use `void *value` instead of `closure`, but signatures match normal Python getset callbacks.

## `sources/binutils-gdb/gdb/python/py-record.c`
- Purpose: defines the generic Python recording object model and dispatches per-method behavior to either btrace or full-recording backends.
- Important symbols: type objects `recpy_record_type`, `recpy_insn_type`, `recpy_func_type`, `recpy_gap_type`, `recpy_aux_type`; constructors `recpy_insn_new`, `recpy_func_new`, `recpy_gap_new`, `recpy_aux_new`; dispatchers `recpy_method`, `recpy_format`, `recpy_goto`, history/begin/end accessors; API entry points `gdbpy_start_recording`, `gdbpy_current_recording`, `gdbpy_stop_recording`.
- Dependencies: `py-record-btrace.h`, `py-record-full.h`, instruction base type from `py-instruction.h`, target/record runtime, current inferior thread lookup.
- Integration role: creates the public Python types and keeps method-specific logic out of Python callers; btrace provides most real functionality, full currently only reports identity.
- Risks: many methods return `NotImplementedError` for non-btrace modes, so callers need method awareness; objects store raw `thread_info*` and no explicit invalidation layer; `goto` docstring mentions `function_call` but implementation only accepts `RecordInstruction` in the btrace backend.
- Study notes: `RecordInstruction` inherits from the base instruction Python type via `tp_base = py_insn_get_insn_type()`; equality/hash for instruction/function/auxiliary objects is based on `(type, thread, method, number)`.

## `sources/binutils-gdb/gdb/python/py-record.h`
- Purpose: shared definitions for Python record wrapper objects and constructors.
- Important symbols: `recpy_record_object` holds `thread_info*` plus `record_method`; `recpy_element_object` holds `thread_info*`, `record_method`, and numeric element id; extern type objects for instruction/function/auxiliary wrappers; constructors for instruction/function/gap/auxiliary objects.
- Dependencies: `inferior.h`, `python-internal.h`, `record.h`.
- Integration role: common ABI between generic record code and method-specific backends.
- Risks: wrappers directly embed raw thread pointers; validity relies on backend accessors re-checking live trace state.
- Study notes: `recpy_gap_new` is the only constructor that does not reference a thread or record method.

## `sources/binutils-gdb/gdb/python/py-ref.h`
- Purpose: RAII/reference-ownership utilities for Python objects plus a mixin for C extension objects that want a Python-visible `__dict__`.
- Important symbols: `gdbpy_ref_policy` maps `incref`/`decref` to `Py_INCREF`/`Py_DECREF`; `gdbpy_ref<T>` aliases `gdb::ref_ptr`; `gdbpy_dict_wrapper` stores a manual `dict` and provides helpers/macros for `__dict__` getter and custom `tp_getattro`/`tp_setattro`.
- Dependencies: `gdbsupport/gdb_ref_ptr.h`, `python-traits.h`.
- Integration role: foundational utility used throughout these files for safe Python reference management and dictionary-backed extension objects like `gdb.Progspace` and `gdb.Field`.
- Risks: objects using `gdbpy_dict_wrapper` must remember both to allocate the dict and to wire the custom attribute access hooks; this is not Python’s normal `tp_dictoffset` path.
- Study notes: `compute_addr` exists to support generic attribute/dict helpers elsewhere in the Python subsystem.

## `sources/binutils-gdb/gdb/python/py-registers.c`
- Purpose: exposes register descriptors and register groups to Python, including cached descriptors, iterators, and register-id parsing.
- Important symbols: `register_descriptor_object` (`regnum`, `gdbarch*`), `reggroup_object`, iterator types for groups and descriptors, per-arch cache `gdbpy_register_object_data`, global reggroup cache `gdbpy_reggroup_object_map`, `gdbpy_parse_register_id`.
- Dependencies: architecture/reggroup APIs, user register mapping, per-arch registries, Python C API.
- Integration role: lets Python enumerate architecture registers, resolve group membership, and accept flexible register identifiers in higher-level APIs.
- Risks: cached wrappers embed raw `gdbarch*`; global reggroup cache is manually cleared only in finalizer; `gdbpy_parse_register_id` accepts names, ints, or descriptor objects, so error cases depend on current architecture and mapping tables.
- Study notes: descriptor iteration filters out unnamed registers and group-incompatible registers; descriptor lookup by name uses `user_reg_map_name_to_regnum`, not direct raw register naming only.

## `sources/binutils-gdb/gdb/python/py-signalevent.c`
- Purpose: constructs Python stop-event objects for signal stops.
- Important symbols: `create_signal_event_object` wraps `create_stop_event_object`, converts `gdb_signal` to a name string, and adds `stop_signal`.
- Dependencies: `py-stopevent.h`, event object creation helpers, `gdb_signal_to_name`.
- Integration role: specialized event constructor used by stop-event emission when the inferior stops for a signal other than trap/zero.
- Risks: small wrapper, but it assumes signal name conversion always succeeds.
- Study notes: event payload is additive: base thread/details info from `create_stop_event_object`, plus `stop_signal`.

## `sources/binutils-gdb/gdb/python/py-stopevent.c`
- Purpose: builds and emits Python stop events, including breakpoint, signal, and fallback generic stop events.
- Important symbols: `create_stop_event_object` attaches `inferior_thread` and `details`; `py_print_bpstat` renders stop reasons into a Python dictionary via `py_ui_out`, including optional `"finish-value"`; `emit_stop_event` chooses breakpoint/signal/generic event type and emits it.
- Dependencies: stop/breakpoint status (`bpstat`), UI-out machinery, thread FSM async-reply info, Python event registry, thread-event helpers.
- Integration role: this is the main translation layer from GDB stop state into Python event objects consumed by `gdb.events.stop`.
- Risks: event selection overwrites `stop_event_obj` if both a breakpoint list and a non-trap signal are present, so the later chosen event type wins; emitted `details` content depends on UI-output formatting code rather than a dedicated schema; no listeners short-circuit all work.
- Study notes: trap and signal-zero are treated as “normal stop reason” cases and delegated to breakpoint/status formatting; breakpoint objects are collected into a Python list only if `py_bp_object` exists.

## `sources/binutils-gdb/gdb/python/py-stopevent.h`
- Purpose: shared declarations for stop-event construction and emission.
- Important symbols: constructors for generic, breakpoint, and signal stop events; `emit_stop_event`.
- Dependencies: `py-event.h`.
- Integration role: interface boundary between event emitters and specialized event constructors.
- Risks: interface is thin; semantic correctness lives in implementations.
- Study notes: this header is the central stop-event API used by both signal-specific and generic stop code.

## `sources/binutils-gdb/gdb/python/py-style.c`
- Purpose: exposes `gdb.Style`, a Python wrapper around `ui_file_style`, supporting both named CLI styles and ad hoc foreground/background/intensity styles.
- Important symbols: `style_object` stores either concrete `ui_file_style` or a cached `style_name`; `stylepy_style_from_name` introspects `show style ...` command trees; `stylepy_init` supports two constructor forms; attribute getters/setters read or mutate foreground/background/intensity; methods `escape_sequence` and `apply` produce ANSI styling.
- Dependencies: `ui-style.h`, color wrappers, CLI command lookup and execution, terminal styling state, `gdb_module` constants `INTENSITY_*`.
- Integration role: gives Python code access to the same style system used by the CLI, including live linkage for named styles that track user configuration changes.
- Risks: named-style objects are lazily re-resolved each use, so a style can become invalid later and start raising; setters for named styles mutate GDB settings via command execution strings; `stylepy_repr` calls attribute getters and string conversions, so representation can fail if style lookup fails.
- Study notes: unnamed styles store concrete color/intensity values; named styles intentionally store only the normalized style command name; `apply` checks `gdb_stdout->can_emit_style_escape()`, while `escape_sequence` checks `term_cli_styling()`.

## `sources/binutils-gdb/gdb/python/py-symbol.c`
- Purpose: exposes `gdb.Symbol` objects and symbol lookup helpers.
- Important symbols: `symbol_object` wraps `symbol*`; registry `sympy_registry` memoizes/invalidate wrappers by objfile or arch ownership; property getters expose type, symtab, names, location class, domain, line, and classification booleans; `sympy_value` reads symbol value optionally in a frame; module functions implement `lookup_symbol`, `lookup_global_symbol`, `lookup_static_symbol`, `lookup_static_symbols`.
- Dependencies: frame/block/symbol lookup APIs, value reading, objfile/symtab/type wrappers, domain conversion helpers, Python registry infrastructure.
- Integration role: primary Python symbol introspection and lookup surface, bridging source-level names to live values and metadata.
- Risks: symbol validity depends on registry invalidation; `sympy_value` notes a visible limitation for nested-function/block-sensitive lookups because it cannot recover the original lookup block; static-symbol lookup behavior changes depending on availability of a selected frame/current block.
- Study notes: symbols not owned by an objfile are tracked against `arch()` instead; `lookup_symbol` returns a 2-tuple `(symbol_or_none, is_field_of_this)`; `is_constant`/`is_function`/`is_variable` are inferred from `loc_class()`.

## `sources/binutils-gdb/gdb/python/py-symtab.c`
- Purpose: exposes `gdb.Symtab` and `gdb.Symtab_and_line`, including source-file metadata, blocks, line tables, and source text extraction.
- Important symbols: `symtab_object` and `sal_object`; registries `stpy_registry` and `salpy_registry` memoize/invalidate wrappers by objfile; `stpy_source_lines` reads cached source lines with optional styling control; SAL getters expose `pc`, `last`, `line`, `symtab`.
- Dependencies: symtab/source/block APIs, source cache, objfile wrappers, line table wrappers, style state (`source_styling`), Python registries.
- Integration role: provides the source-oriented side of Python debugging APIs, and is heavily used by other wrappers that translate PCs into source locations.
- Risks: `sal_object` owns a heap copy of `symtab_and_line`, so invalidation is manual and tied to objfile lifecycle; `source_lines` validates ranges carefully but depends on source cache availability and current styling mode; some SALs may have `symtab == nullptr`.
- Study notes: `symtab_to_symtab_object` memoizes only non-null symtabs; `source_lines` returns `None` when source cannot be read, not an empty tuple; SAL stringification falls back to `"<unknown>"` when no symtab is attached.

## `sources/binutils-gdb/gdb/python/py-threadevent.c`
- Purpose: thread-related Python event helpers.
- Important symbols: `py_get_event_thread` resolves the event thread in non-stop mode and otherwise returns `None`; `create_thread_event_object` adds `inferior_thread`; `emit_thread_exit_event` emits `thread_exited`.
- Dependencies: event framework, inferior/thread runtime, `non_stop` execution mode.
- Integration role: shared helper layer for stop and thread lifecycle events.
- Risks: in non-stop mode, failing to resolve the thread is an error; in all-stop mode callers receive `None` instead of a concrete thread object by design.
- Study notes: stop-event creation in `py-stopevent.c` depends on these helpers for consistent thread attachment.

## `sources/binutils-gdb/gdb/python/py-tui.c`
- Purpose: enables Python-defined TUI windows and exposes `gdb.TuiWindow` wrappers for rendering, scrolling, clicking, writing, and title management.
- Important symbols: `gdbpy_tui_window` is the Python-visible wrapper; `tui_py_window` subclasses `tui_win_info` and forwards lifecycle/render/scroll/click hooks into Python methods on the user object; `gdbpy_tui_window_maker` stores user constructors and registers them with the TUI; `gdbpy_register_tui_window` is the public entry point.
- Dependencies: compiled only under `#ifdef TUI`; curses window management, TUI layout/rendering APIs, observer/event system, Python interpreter embedding.
- Integration role: lets Python extend the ncurses TUI with custom panes while still participating in GDB’s TUI refresh/layout machinery.
- Risks: wrapper validity depends on both `window != nullptr` and `tui_active`; Python callbacks are optional and failure is logged via `gdbpy_print_stack`; lifetime management is subtle because C++ window objects, Python wrappers, and Python user objects reference one another and must be cleaned up under the GIL.
- Study notes: rendering writes to an inner curses window to preserve borders; `write(full_window=True)` erases before output; finalization invalidates all registered window makers so their stored Python constructors can be released safely.

## `sources/binutils-gdb/gdb/python/py-type.c`
- Purpose: exposes `gdb.Type`, `gdb.Field`, and type iterators, including field inspection, type construction/transformation, template argument lookup, and type metadata queries.
- Important symbols: `type_object`, `field_object`, `typy_iterator_object`; `convert_field` synthesizes Python `gdb.Field` objects by populating dynamic attributes on a dict-backed wrapper; methods support `array`, `vector`, `pointer`, `reference`, `target`, `const`, `volatile`, `unqualified`, `strip_typedefs`, `range`, `template_argument`, field iteration/mapping, and `optimized_out`.
- Dependencies: type/value systems, demangling/template parsing, language/type printers, objfile registries, Ada helpers, Python dict-wrapper utilities.
- Integration role: this is the core Python reflection layer for GDB types and is also used by other wrappers that need to materialize a `gdb.Type`.
- Risks: type lifetime is complex, handled by `typy_registry` plus `typy_invalidator`, which copies objfile-owned types to arch-owned types when objfiles go away; many operations call `check_typedef`, `lookup_*_type`, or demangler paths that can throw; field objects are mostly dynamic attribute bags, so attribute presence depends on how `convert_field` populated them.
- Study notes: `gdb.Type` acts both like an object and a mapping keyed by field name; array `fields()` is a special case that returns a single range field; legacy template argument resolution parses demangled type names when DWARF template metadata is absent.
