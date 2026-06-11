## `sources/binutils-gdb/gdb/python/py-finishbreakpoint.c`
- Purpose: implements `gdb.FinishBreakpoint` as a Python subtype of `gdb.Breakpoint`, including return-value capture and out-of-scope handling for “finish” semantics.
- Important symbols: `finish_breakpoint_object` stores cached `func_symbol`, `function_value`, `return_value`, and `initiating_frame`; `bpfinishpy_init` validates the target frame and plants a temporary breakpoint at the caller PC; `bpfinishpy_pre_stop_hook` computes `return_value` with `get_return_value`; `bpfinishpy_post_stop_hook` disables and marks the breakpoint for deletion; `bpfinishpy_detect_out_scope_cb` detects when execution leaves the initiating frame; `finish_breakpoint_object_type` exposes `return_value`.
- Dependencies: frame APIs (`frame_object_to_frame_info`, `get_prev_frame`, `frame_unwind_caller_id`), breakpoint APIs (`create_breakpoint`, `disable_breakpoint`, `delete_breakpoint`), Python bridge helpers, observer hooks (`normal_stop`, `inferior_exit`), and symbol/value conversion helpers.
- Integration role: ties Python finish breakpoints into GDB’s stop/delete lifecycle and observer system; coordinates with generic breakpoint machinery through `gdbpy_breakpoint_object`.
- Risks: many paths intentionally swallow exceptions when probing return types/values, so Python may silently lose `return_value`; frame validity is sensitive around inline/dummy/outermost frames; out-of-scope detection depends on frame IDs and current program space.
- Study notes: focus on the three hook phases (`init`, `pre_stop`, `post_stop`) and the separate out-of-scope path; this file is a good example of mixing Python callbacks with GDB observer cleanup.

## `sources/binutils-gdb/gdb/python/py-frame.c`
- Purpose: exposes stack frames as `gdb.Frame`, wrapping `frame_info_ptr` identity and offering inspection/navigation APIs.
- Important symbols: `frame_object` stores `frame_id`, `gdbarch`, and `frame_id_is_next` for corrupt-stack edge cases; `frame_object_to_frame_info` reconstructs a live frame; `frame_info_to_frame_object` builds Python wrappers; methods cover name/type/arch/PC/registers/blocks/function/navigation/SAL/variable lookup/selection/language/static link; `frapy_richcompare` only supports `==`/`!=`.
- Dependencies: core frame stack APIs, block/symbol/value APIs, charset/language helpers, and Python conversion helpers. `FRAPY_REQUIRE_VALID` centralizes invalid-frame checks.
- Integration role: foundational wrapper used by many other Python-facing subsystems, including finish breakpoints, frame filters, register-change events, and selected-frame helpers.
- Risks: frame objects are identity-based and can become invalid as execution changes; `frame_id_is_next` is a deliberate hack for corrupt stacks and is important when interpreting equality or liveness; variable lookup may depend on implicit block selection.
- Study notes: the invalid/corrupt-frame handling is the most non-obvious part; compare `frame_object_to_frame_info` with `frame_info_to_frame_object` to understand how Python frame handles survive partial stack corruption.

## `sources/binutils-gdb/gdb/python/py-framefilter.c`
- Purpose: drives Python frame filters and decorators for CLI/MI backtraces, argument/local printing, and elided frame trees.
- Important symbols: `extract_sym`/`extract_value` interpret Python “Symbol Value” protocol objects; `enumerate_args` and `enumerate_locals` materialize filtered args/locals; `py_print_frame` renders one decorated frame, including recursive `elided()` children; `bootstrap_python_frame_filters` imports `gdb.frames.execute_frame_filters`; `gdbpy_apply_frame_filter` is the public entrypoint.
- Dependencies: UI output (`ui_out`, MI/CLI formatting), stack/frame/symbol/value printing, source lookup, minimal symbols, language selection, Python callbacks, and `frame_info_to_frame_object` from `py-frame.c`.
- Integration role: main bridge between Python-defined frame decorators and GDB’s native backtrace/MI printers; handles both rich CLI output and structured MI output.
- Risks: correctness depends on Python decorators obeying expected callback contracts (`inferior_frame`, `function`, `frame_args`, `frame_locals`, `elided`); symbol-only vs synthetic string/value paths can affect language and value lookup; error handling is intentionally per-frame to avoid aborting the whole backtrace.
- Study notes: read `gdbpy_apply_frame_filter` first, then `py_print_frame`, then the arg/local helpers; MI/CLI branching is pervasive and explains much of the complexity.

## `sources/binutils-gdb/gdb/python/py-function.c`
- Purpose: implements Python-backed convenience functions as `gdb.Function`, registering them into GDB’s internal function table.
- Important symbols: `convert_values_to_python` converts GDB `value*` argv to a Python tuple; `fnpy_call` invokes the Python object’s `invoke` method and converts the result back to a GDB value; `fnpy_init` extracts the function name and docstring, then calls `add_internal_function`.
- Dependencies: value conversion helpers, Python call/exception helpers, CLI internal-function registration, charset/docstring normalization, and current language/architecture state via `gdbpy_enter`.
- Integration role: lets Python objects participate in expression evaluation as debugger-side functions, not just commands.
- Risks: missing or malformed `invoke` results escalate as GDB errors; registration happens during Python object init, so repeated/duplicate names depend on `add_internal_function` semantics outside this file; docstring extraction is opportunistic.
- Study notes: the important boundary is `fnpy_call`, where Python execution is re-entered from GDB expression evaluation.

## `sources/binutils-gdb/gdb/python/py-gdb-readline.c`
- Purpose: installs a GDB-managed readline callback for Python interactive input and disables Python’s `readline` module import to avoid non-reentrant conflicts.
- Important symbols: `gdbpy_readline_wrapper` forwards to `command_line_input`, maps EOF to an empty allocated string, appends newline for Python, and converts GDB exceptions to Python errors; `gdbpy_initialize_gdb_readline` injects a `MetaPathFinder` that blocks `readline` imports and then sets `PyOS_ReadlineFunctionPointer`.
- Dependencies: GDB top-level CLI input (`command_line_input`), Python runtime hooks, and Python exception/GIL helpers.
- Integration role: protects the embedded Python REPL and `raw_input`-style flows from conflicting with GDB’s own readline ownership.
- Risks: this relies on import-order assumptions (`sys.meta_path.insert(2, ...)`); exception handling is subtle because the callback runs without the GIL; behavior intentionally diverges from stock Python `readline`.
- Study notes: the embedded Python code string is part of the functional design, not just setup noise.

## `sources/binutils-gdb/gdb/python/py-inferior.c`
- Purpose: implements `gdb.Inferior`, its memory/process/environment APIs, and most Python event emission tied to inferior/thread/objfile lifecycle.
- Important symbols: `inferior_to_inferior_object` maintains one Python wrapper per `inferior` via `registry`; `infpy_read_memory`/`infpy_write_memory`/`infpy_search_memory` expose inferior memory operations; `infpy_set_args`, env mutators, and getters expose launch/process metadata; observer callbacks (`python_on_normal_stop`, `python_on_resume`, `python_new_objfile`, `python_new_inferior`, `python_context_changed`, etc.) emit Python events.
- Dependencies: inferior/thread/progspace/objfile APIs, observer framework, event helpers from `py-event.h`, thread wrappers from `py-infthread.c`, frame wrappers from `py-frame.c`, memory-buffer support from `py-membuf.c`, and architecture wrappers.
- Integration role: central coordination point for Python-facing process state and runtime event delivery; also owns per-inferior thread wrapper maps.
- Risks: object validity is manual (`inferior` pointer nulled on deletion); memory APIs rely on scoped inferior switching and can throw target/memory exceptions; event callbacks assume current inferior/arch availability in several places.
- Study notes: separate the file mentally into three areas: wrapper lifetime/registry, imperative APIs, and observer-to-event glue.

## `sources/binutils-gdb/gdb/python/py-infevents.c`
- Purpose: constructs and emits Python event objects for inferior calls, memory changes, and register changes.
- Important symbols: `create_inferior_call_event_object`, `create_register_changed_event_object`, `create_memory_changed_event_object`; public emitters `emit_inferior_call_event`, `emit_memory_changed_event`, `emit_register_changed_event`.
- Dependencies: generic event helpers from `py-event.h`, frame wrapping from `frame_info_to_frame_object`, PTID conversion from `gdbpy_create_ptid_object`, and Python integer conversion helpers.
- Integration role: low-level event-construction layer called by observer callbacks in `py-inferior.c`.
- Risks: event creation failure just returns `-1`; listener checks are coarse-grained by event registry, so type-specific failures are deferred to callers.
- Study notes: this file is intentionally small; useful mainly for mapping observer inputs to Python event payload schemas.

## `sources/binutils-gdb/gdb/python/py-infthread.c`
- Purpose: implements `gdb.InferiorThread`, including thread identity, state inspection, handle translation, and thread selection.
- Important symbols: `create_thread_object` binds a thread to its owning inferior wrapper; getters expose `name`, `details`, `num`, `global_num`, `ptid`, `ptid_string`, `inferior`; methods include `switch`, `is_stopped`, `is_running`, `is_exited`, `handle`, `is_valid`; `gdbpy_create_ptid_object` standardizes `(pid, lwp, tid)` tuples.
- Dependencies: thread/inferior target APIs, `inferior_to_inferior_object`, target-specific extra info and thread-handle conversion, and Python dict-wrapper accessors.
- Integration role: companion to `py-inferior.c`; thread objects are stored in each inferior’s thread map and are used by event payloads and selection helpers.
- Risks: object validity is manual (`thread` set to `nullptr` on exit); `ptid_string` temporarily switches inferior context before calling target hooks; thread handles are target-library-specific and may be absent.
- Study notes: thread lifetime is managed externally by `py-inferior.c` observers; this file mostly exposes properties and commands on top of that ownership model.

## `sources/binutils-gdb/gdb/python/py-instruction.c`
- Purpose: defines the abstract Python `gdb.Instruction` type used as a base for instruction objects.
- Important symbols: `py_insn_type` is lazily initialized; `py_insn_getter` raises `NotImplementedError` for abstract properties; `py_insn_get_insn_type` fills `tp_name`, `tp_doc`, `tp_getset`, `tp_basicsize`, and calls `gdbpy_type_ready`.
- Dependencies: only `py-instruction.h`/`python-internal.h` type machinery.
- Integration role: provides a shared abstract ABI surface (`pc`, `data`, `decoded`, `size`) for other instruction-producing Python bindings.
- Risks: getters are intentionally unusable unless subclasses override them; lazy initialization resets `tp_new` on failure to allow retry, which matters for initialization ordering.
- Study notes: this is a type-definition file, not an instruction-decoding implementation.

## `sources/binutils-gdb/gdb/python/py-instruction.h`
- Purpose: declares the accessor for the lazily initialized `gdb.Instruction` Python type.
- Important symbols: `py_insn_get_insn_type()`.
- Dependencies: `python-internal.h`.
- Integration role: lightweight header boundary so other code can request the ready-to-use instruction type without duplicating init logic.
- Risks: callers must handle `nullptr` on `PyType_Ready` failure.
- Study notes: the header documents the retry-on-failure contract explicitly; that contract explains the lazy init pattern in `py-instruction.c`.

## `sources/binutils-gdb/gdb/python/py-lazy-string.c`
- Purpose: implements `gdb.LazyString`, a Python wrapper for deferred string materialization from inferior memory plus associated type/encoding metadata.
- Important symbols: `lazy_string_object` stores `address`, `encoding`, `length`, and a Python type object; `gdbpy_create_lazy_string_object` validates pointer/array semantics and creates wrappers; `stpy_convert_to_value` turns the lazy string back into a lazy `gdb.Value`; `gdbpy_extract_lazy_string` unpacks the representation; `stpy_str` prints via `val_print_string`.
- Dependencies: GDB type/value/value-printing machinery, Python type wrappers, charset/language print options, and type conversion helpers.
- Integration role: supports pretty-printers and Python APIs that want string metadata without forcing immediate inferior memory reads.
- Risks: pointer-vs-array length handling is subtle, especially zero/null pointers and the “length `-1` means unknown/until-NUL” convention; object deallocation only frees encoding, while the stored type lifetime depends on the Python type wrapper.
- Study notes: the key design choice is preserving the type as a Python object rather than a raw `struct type *`, so the wrapper survives objfile invalidation rules better.

## `sources/binutils-gdb/gdb/python/py-linetable.c`
- Purpose: exposes source line table data as `gdb.LineTable`, `gdb.LineTableEntry`, and `gdb.LineTableIterator`.
- Important symbols: `linetable_object` stores a Python `gdb.Symtab` wrapper to preserve validity checks; `symtab_to_linetable_object` builds line tables; `ltpy_get_pcs_for_line`, `ltpy_has_line`, `ltpy_get_all_source_lines` are the main query APIs; iterator logic in `ltpy_iter`/`ltpy_iternext` skips internal line `0` markers.
- Dependencies: symtab/linetable APIs, objfile lookup for relocated PCs, Python validity helpers, and generic Python type machinery.
- Integration role: gives Python code structured access to executable source lines and PC mappings without exposing raw linetable internals.
- Risks: all validity is indirect through the backing symtab object; line tables may be absent and raise runtime errors; iteration filters out sentinel/internal entries, so Python does not see the exact raw table.
- Study notes: the tuple-returning `line()` method intentionally supports multiple PCs per source line, which is important when studying optimized or duplicated code regions.

## `sources/binutils-gdb/gdb/python/py-membuf.c`
- Purpose: wraps raw inferior-memory bytes in a Python object that backs a `memoryview`, used by `Inferior.read_memory`.
- Important symbols: `membuf_object` stores `buffer`, source `addr`, and `length`; `gdbpy_buffer_to_membuf` creates the object then returns `PyMemoryView_FromObject`; `get_buffer` fills a `Py_buffer` with contiguous char-format data; `mbpy_str` provides a descriptive string.
- Dependencies: Python buffer protocol plus `python-internal.h` helpers and `gdbpy_enter::get_gdbarch()` for address formatting.
- Integration role: data transport layer between GDB memory reads and Python consumers that want zero-copy-ish buffer semantics.
- Risks: ownership is delicate because the exposed object is usually accessed through a `memoryview`; buffer mutability/read-only flags are fixed here (`readonly=0` in `PyBuffer_FillInfo`), so semantics depend on Python-side use.
- Study notes: the returned object to Python is typically the memoryview, not the raw `gdb.Membuf` instance.

## `sources/binutils-gdb/gdb/python/py-mi.c`
- Purpose: provides Python access to MI command execution and MI-formatted notifications/results.
- Important symbols: `py_ui_out` methods (`add_field`, `do_begin`, `do_end`, `do_field_*`) build Python dict/list results from MI UI output; `gdbpy_execute_mi_command` runs an MI command using a temporary `py_ui_out` and returns structured Python data; `serialize_mi_result_1`/`serialize_mi_results` convert Python dicts/lists/iterators/scalars back into MI output; `gdbpy_notify_mi` emits async MI notifications to all MI interpreters.
- Dependencies: MI parser/executor/interpreter APIs, `ui_out`, Python string/integer conversion, UI iteration macros, and terminal redirection helpers.
- Integration role: bidirectional bridge between Python and MI: execute MI and get Python objects, or generate MI notifications/results from Python data.
- Risks: MI field-name validation is strict (`[A-Za-z][A-Za-z0-9_-]*`); oversized Python ints fall back to string serialization; recursive serialization accepts sequences/iterators broadly, so surprising Python objects may serialize in unintended ways.
- Study notes: understand the two directions separately: `gdbpy_execute_mi_command` is MI->Python, `serialize_mi_results`/`gdbpy_notify_mi` are Python->MI.

## `sources/binutils-gdb/gdb/python/py-micmd.c`
- Purpose: implements Python-defined MI commands via `gdb.MICommand`, including installation into and removal from the MI command table.
- Important symbols: `micmdpy_object` stores the installed `mi_command_py*` backlink and owned command-name string; `mi_command_py` subclasses `mi_command` and dispatches to Python `invoke`; `micmdpy_install_command` installs or hot-swaps Python commands; `micmdpy_uninstall_command` removes them; `micmdpy_init` validates names and registers commands; `installed` property toggles runtime availability.
- Dependencies: MI command table APIs (`mi_cmd_lookup`, `insert_mi_cmd_entry`, `remove_mi_cmd_entry`), Python call helpers, MI result serialization from `py-mi.c`, charset helpers, and debug command registration.
- Integration role: lets Python extend the MI command set, including replacing earlier Python MI commands under the same name while forbidding replacement of native MI commands.
- Risks: lifecycle/ownership is subtle because the C++ command object holds a Python ref while the Python object owns the command-name storage; reinitialization with a different name is forbidden to avoid invalid self-deletion scenarios; results from `invoke` must be dict-or-`None`.
- Study notes: `swap_python_object` is the most delicate code here; it preserves the installed MI command while replacing the Python implementation object.

## `sources/binutils-gdb/gdb/python/py-newobjfileevent.c`
- Purpose: constructs and emits Python events for new objfiles, freeing objfiles, and clearing all objfiles in a program space.
- Important symbols: `create_new_objfile_event_object`, `create_free_objfile_event_object`, `create_clear_objfiles_event_object`; public emitters `emit_new_objfile_event`, `emit_free_objfile_event`, `emit_clear_objfiles_event`.
- Dependencies: event helpers, objfile/progspace wrapper constructors, and listener registry checks from `py-event.h`.
- Integration role: support layer used by observer callbacks in `py-inferior.c` so Python listeners get object-file lifecycle notifications.
- Risks: wrapper creation can fail if the underlying objfile/progspace cannot be converted; per-event payload field names differ (`new_objfile`, `objfile`, `progspace`) and are part of the exposed API.
- Study notes: useful as a reference for how GDB maps native lifecycle events into lightweight Python event schemas.

## `sources/binutils-gdb/gdb/python/py-obj-type.c`
- Purpose: helper layer for retrieving fully qualified Python type names in a version- and ABI-aware way.
- Important symbols: `gdb_py_tp_name` selects among `PyType_GetFullyQualifiedName` (3.13+), `tp_name` for non-heap types, `PyType_GetQualName` (3.11+), or direct `PyHeapTypeObject::ht_qualname` fallback; `gdbpy_py_obj_tp_name` applies that to `Py_TYPE(self)`.
- Dependencies: Python C API version macros and `py-obj-type.h`.
- Integration role: centralizes user-visible type-name extraction used in error messages and repr helpers across the Python binding layer.
- Risks: returns `const char *` backed by Python objects obtained inside the function; the code assumes `PyUnicode_AsUTF8AndSize` result remains usable long enough for immediate consumption, but it does not hold explicit references after return.
- Study notes: this file is about compatibility across Python 3.10–3.13+ and stable-ABI differences, not GDB logic.

## `sources/binutils-gdb/gdb/python/py-obj-type.h`
- Purpose: declares helpers for retrieving fully qualified Python type names from `PyTypeObject*` and `PyObject*`.
- Important symbols: `gdb_py_tp_name`, `gdbpy_py_obj_tp_name`.
- Dependencies: Python API types via included context.
- Integration role: shared header for more precise type names in diagnostics throughout the Python integration layer.
- Risks: callers should treat returned strings as ephemeral API-derived pointers, not owned storage.
- Study notes: pairs with `py-obj-type.c`; useful when tracing error reporting paths that mention Python-side type names.

## `sources/binutils-gdb/gdb/python/py-objfile.c`
- Purpose: implements `gdb.Objfile`, including metadata access, search helpers, per-objfile extension registries, and singleton wrapper management.
- Important symbols: `objfile_object` stores raw `objfile*` plus Python containers for `printers`, `frame_filters`, `frame_unwinders`, `type_printers`, and `xmethods`; `objfile_to_objfile_object` maintains one wrapper per objfile via registry; getters expose filename/username/owner/build-id/progspace/is-file; methods include `add_separate_debug_file`, `lookup_global_symbol`, `lookup_static_symbol`; global `gdbpy_lookup_objfile` searches current program-space objfiles by filename or build-id.
- Dependencies: objfile/symfile/build-id/symbol search APIs, progspace and inferior context, dict-wrapper support, and the generic Python conversion layer.
- Integration role: root attachment point for many Python extensions that are scoped to a specific object file, especially pretty-printers and frame filters.
- Risks: validity is pointer-based and objfiles can disappear asynchronously; build-id lookup excludes separate debug objfiles and requires strict hex formatting; container attributes are mutable and type-checked only at assignment time.
- Study notes: the file doubles as both metadata wrapper and extension registry; the singleton-per-objfile pattern mirrors `py-inferior.c`.

## `sources/binutils-gdb/gdb/python/py-param.c`
- Purpose: implements Python-defined GDB `set/show` parameters as `gdb.Parameter`, with support for many native parameter types.
- Important symbols: `py_param_types` and `param_to_var[]` map Python constants to GDB `var_types`; `parmpy_object` stores the active value plus enum metadata; `make_setting` wraps stored state into the generic `setting` abstraction; `set_parameter_value` validates and assigns Python `value`; `parmpy_init` parses constructor args, computes enum values, derives doc strings, and registers paired set/show commands via `add_setshow_generic`.
- Dependencies: CLI set/show command registration APIs, parameter/setting abstractions, Python string/int/bool handling, color support from `py-color.h`, and command-name parsing/docstring helpers.
- Integration role: lets Python add first-class debugger parameters that behave like native GDB settings, including help text and `show` behavior.
- Risks: ownership is tricky for enum string tables and heap-allocated `std::string`; range/literal validation for integer-like settings is nuanced (`unlimited`, `None`, zero/nonzero variants); `parmpy_dealloc` only destroys stored C++ state and does not obviously call `tp_free`, so object finalization deserves scrutiny.
- Study notes: `param_to_var[]` and `set_parameter_value` are the key tables/functions for understanding semantics; this file is one of the more type-system-heavy Python bridge pieces.
