## `sources/binutils-gdb/gdb/python/py-uiout.h`
- Purpose: declares `py_ui_out`, a `ui_out` subclass that captures GDB UI output into Python objects instead of streams, initializing itself as a top-level tuple-like container in the constructor.
- Important symbols: `py_ui_out::result()` returns the constructed `gdbpy_ref<>` or restores a deferred Python exception from `m_error`; `object_desc` tracks stack state with `field_name`, `obj`, and `ui_out_type`; `add_field`, `do_begin`, `do_end`, and field emitters are the core object-building hooks.
- Configuration/behavior: forces `do_is_mi_like_p()` to `true`, disables styling via `can_emit_style_escape() == false`, treats tables as lists in `do_table_begin/end`, and no-ops all stream/progress/text/wrapping hooks not needed for structural capture.
- Dependencies: tightly coupled to `python-internal.h` for `gdbpy_ref<>` and Python error transport, and `ui-out.h` for the output protocol and `ui_out_type`.
- Integration role: acts as the bridge for Python-facing APIs that need structured MI-like output serialization without writing to a `ui_file`.
- Risks/study notes: object lifetime and stack discipline matter because `result()` moves `current().obj`; `current_stream()` always returning `nullptr` means this class is unusable for text-stream consumers; actual semantics depend on unseen implementations of `do_begin`, `do_end`, and `add_field`.

## `sources/binutils-gdb/gdb/python/py-unwind.c`
- Purpose: implements GDB’s Python frame unwinder interface, exposing `gdb.PendingFrame` and `gdb.UnwindInfo` objects to Python and installing a `frame_unwind_python` shim into each architecture.
- Important symbols: `pending_frame_object` stores `frame_info_ptr *` plus `gdbarch`; `unwind_info_object` stores the originating pending frame, a `frame_id`, and saved registers; `pyuw_object_attribute_to_pointer` extracts `sp`/`pc`/`special` fields from Python frame-id-like objects; `frame_unwind_python::{sniff,this_id,prev_register,dealloc_cache}` implement the native unwinder contract.
- Configuration/behavior: `pyuw_debug` is exposed through `set/show debug py-unwind`; `PENDING_FRAMEPY_REQUIRE_VALID` guards stale frame access; `pending_framepy_create_unwind_info` supports three frame-id construction modes depending on presence of `sp`, `pc`, and `special`.
- Dependencies: relies on GDB frame/value/register APIs (`frame-unwind.h`, `regcache.h`, `stack.h`, `user-regs.h`, `value_object_to_value`, `value_to_value_object`), Python runtime helpers from `python-internal.h`, and the observer/registry infrastructure for per-architecture unwinder registration.
- Integration role: `pyuw_on_new_gdbarch` prepends one Python unwinder shim per `gdbarch`; `sniff()` creates a temporary `PendingFrame`, calls `gdb._execute_unwinders`, validates the returned `(UnwindInfo, name)` tuple, and materializes a native cached register array used later by `prev_register()`.
- Risks: `pending_frame_object` manually heap-allocates `frame_info_ptr` because it is not trivially default-constructible; stale-frame handling is explicit and many methods error once `frame_info` becomes `nullptr`; `add_saved_register` silently drops optimized-out/unavailable values, which improves robustness but can hide Python-side mistakes; the cached frame uses manual placement construction plus manual destruction, so layout/count bugs would be serious.
- Study notes: this file is the clearest example of GDB’s Python boundary pattern: enter Python with `gdbpy_enter`, wrap native exceptions with `gdbpy_handle_gdb_exception`, and convert Python-returned objects into native cached state before leaving the interpreter.

## `sources/binutils-gdb/gdb/python/py-utils.c`
- Purpose: provides shared Python utility helpers for string conversion, exception translation, attribute access helpers for objects with `__dict__`, numeric/address conversion, and docstring indentation cleanup.
- Important symbols: `python_string_to_unicode`, `python_string_to_target_string`, `python_string_to_host_string`, `host_string_to_python_string`; `gdbpy_err_fetch::{to_string,type_to_string}`; `gdbpy_convert_exception`, `gdbpy_handle_exception`; `get_addr_from_python`; generic attribute helpers `gdb_py_generic_getattro/setattro`; `gdbpy_fix_doc_string_indentation`.
- Configuration/behavior: string conversion is Python-3-centric and accepts only Unicode objects; target charset comes from `gdbpy_enter::get_gdbarch()`; `gdbpy_handle_exception` հատուկ-cases `KeyboardInterrupt`, `SystemExit`, and `gdb.GdbError` to avoid noisy stack traces for user-facing errors.
- Dependencies: uses `charset.h`, `value.h`, `top.h`, and many Python glue types from `python-internal.h`; `get_addr_from_python` interoperates with `gdb.Value` objects via `value_as_address`.
- Integration role: this is common substrate used by many Python-facing modules for safe exception propagation and host/target charset handling; the generic get/setattro helpers support Python extension objects that keep per-instance dictionaries outside standard Python layout.
- Risks: `python_string_to_unicode` now rejects non-Unicode inputs despite comments mentioning 8-bit strings; attribute helper fallback logic must keep Python exceptions consistent or CPython reports `SystemError`; `gdbpy_fix_doc_string_indentation` rewrites in place and assumes only shrinking transforms.
- Study notes: the exception path is worth tracing end-to-end: native code catches `gdb_exception`, calls `gdbpy_convert_exception`, and later higher layers may reconstitute text using `gdbpy_err_fetch`.

## `sources/binutils-gdb/gdb/python/py-value.c`
- Purpose: implements the `gdb.Value` Python type, including construction, conversions, arithmetic, subscripting, formatting, lazy fetching, assignment, inferior calls, and value-history/convenience-variable helpers.
- Important symbols: `value_object` holds the wrapped `struct value *` plus cached Python objects for `address`, `dynamic_type`, and raw `bytes`; global `values_in_python` tracks all exposed values for preservation across objfile discard; `valpy_init`, `value_to_value_object`, `value_object_to_value`, and `convert_value_from_python` are the core conversion path.
- Configuration/behavior: `gdb.Value(val, type=None)` either converts from Python scalar/string/value/lazy-string or interprets a buffer against a provided `gdb.Type`; `bytes` setter requires exact size; `format_string` is keyword-only and mirrors many `print` settings; numeric slots map Python operators to GDB expression/value semantics.
- Dependencies: deep coupling to GDB’s value/type system (`value.h`, `expression.h`, `target-float.h`, `infcall.h`, `ada-lang.h`, `cp-abi.h`, `valprint.h`) and Python helpers from `python-internal.h`.
- Integration role: this is the central bridge between Python code and GDB runtime values. Other Python modules, including unwinders and xmethods, pass `gdb.Value` instances through these APIs and rely on `convert_value_from_python` for round-tripping back into native `struct value`.
- Risks: lifetime management is manual and global; `note_value`/`valpy_dealloc` maintain an intrusive linked list for preservation, so corruption would affect all live Python values; many operations allocate temporary GDB values under `scoped_value_mark`; `convert_value_from_python` uses target-language string creation and type sizes, so behavior is architecture/language sensitive; `__getitem__` accepts either strings, `gdb.Field`, or subscript values, making error paths subtle.
- Study notes: focus on these clusters separately: object lifecycle (`valpy_clear_value`, preservation list), conversion rules (`convert_value_from_python`, `valpy_long/float/string`), mutation (`assign`, `bytes` setter), and operator dispatch (`valpy_binop_throw`, `valpy_richcompare_throw`).

## `sources/binutils-gdb/gdb/python/py-varobj.c`
- Purpose: adapts Python pretty-printer child iterators into GDB’s `varobj_iter` interface for dynamic varobj expansion.
- Important symbols: `py_varobj_iter` stores the owning `varobj`, the Python iterator, the next raw index, and a snapshot of `value_print_options`; `next()` consumes Python `(name, value)` tuples and converts each child value with `convert_value_from_python`.
- Configuration/behavior: if Python iteration ends normally, `next()` returns `NULL`; if a Python `gdb.MemoryError` is raised, it synthesizes a placeholder child named like `"<error at N>"` using the error text; other Python errors print the stack and abort iteration.
- Dependencies: `varobj.h`, `varobj-iter.h`, `valprint.h`, and `python-internal.h`; uses `gdbpy_enter_varobj` and `gdbpy_current_print_options` restoration to execute printer code in the right context.
- Integration role: `py_varobj_get_iterator` checks for a printer `children` attribute, calls it, obtains a Python iterator, and wraps it in `py_varobj_iter` so MI/TUI/CLI varobj consumers can enumerate Python-defined children.
- Risks: expects each yielded item to parse as `"sO"`; malformed printer output triggers an error; conversion of child values is eager and can fail per child; iterator teardown must reacquire the Python context before `Py_XDECREF`.
- Study notes: this file is narrow but important for debugger UI behavior, especially how it degrades memory errors into synthetic children rather than hard-failing the entire listing.

## `sources/binutils-gdb/gdb/python/py-xmethods.c`
- Purpose: implements Python-backed xmethods (“debug methods”), including matcher discovery, worker construction, argument-type/result-type queries, and invocation.
- Important symbols: `python_xmethod_worker` wraps a Python worker object and the matched `this` type; `invoke_match_method` checks matcher `enabled`, then calls its `match` method; `gdbpy_get_matching_xmethod_workers` aggregates matchers from objfiles, current program space, and global `gdb.xmethods`.
- Configuration/behavior: cached Python string objects `py_match_method_name` and `py_get_arg_types_method_name` are initialized once; `do_get_result_type` is backward-compatible and treats missing `get_result_type` as acceptable, returning success with `nullptr` result type.
- Dependencies: depends on extension-language interfaces (`extension-priv.h`), objfile/program-space Python wrappers, `value_to_value_object`, `convert_value_from_python`, and GDB type/value casting helpers.
- Integration role: bridges native method resolution to Python extensibility. Matchers return either `None`, a single worker, or a sequence of workers; worker invocation casts `obj` to the expected `this` type form, packages arguments as `gdb.Value` objects, calls the Python worker, then converts the return back into a native `value`.
- Risks: discovery concatenates matcher sequences repeatedly, so failures anywhere abort the whole lookup; worker return values and `get_arg_types`/`get_result_type` outputs are only type-checked at runtime; `PyTuple_SetItem` steals references, so ownership correctness is critical.
- Study notes: the key design pattern is normalization of `this` before Python calls: pointer, reference, and plain-object receivers are all coerced to the matcher’s declared type to keep Python worker logic simpler.

## `sources/binutils-gdb/gdb/python/python-config.py`
- Purpose: small helper script that emits Python build/link flags for GDB’s build system, similar to upstream `python-config`.
- Important symbols/configuration: supports `--prefix`, `--exec-prefix`, `--includes`, `--libs`, `--cflags`, `--ldflags`, and `--help`; uses `sysconfig.get_config_var`, `sysconfig.get_path`, `sys.prefix`, `sys.exec_prefix`, Python `VERSION`, and optional `sys.abiflags`.
- Behavior: normalizes Windows paths to forward slashes for Cygwin/tooling compatibility; `--cflags` extends include flags with `CFLAGS`; `--ldflags` adds `-L$LIBPL` or Windows `prefix/libs` when Python is not shared, and appends `LINKFORSHARED`.
- Dependencies: Python stdlib only: `getopt`, `os`, `sys`, `sysconfig`.
- Integration role: emits command-line-friendly compiler/linker fragments used when building GDB’s Python support against the host Python installation.
- Risks/study notes: output is order-sensitive because it prints per requested flag in argument order; `split()`-based handling assumes shell-safe config vars; behavior is intentionally platform-conditional only where visible in the script.

## `sources/binutils-gdb/gdb/python/python-internal.h`
- Purpose: central private header for GDB’s Python integration, defining compatibility wrappers, initialization machinery, core RAII helpers, public internal APIs, and registry utilities used across `py-*.c` files.
- Important symbols: `gdbpy_ref<>`-centric wrappers such as `gdbpy_call_method`, `gdb_PyArg_ParseTupleAndKeywords`, `gdbpy_type_ready`; lifecycle/exception classes `gdbpy_initialize_file`, `gdbpy_err_fetch`, `gdbpy_enter`, `gdbpy_allow_threads`, `gdbpy_gil`; many extern declarations for Python object converters and module functions; `py_none/py_true/py_false/py_notimplemented`.
- Configuration/compatibility: aggressively normalizes Python/C API differences across Python versions and platforms by undefining conflicting feature macros before `Python.h`, backfilling `Py_NewRef`, wrapping deprecated/const-incorrect APIs, and conditionally including `python-limited-api-missing.h` when `Py_LIMITED_API` is active.
- Dependencies: pulls in GDB extension/registry infrastructure and forward-declares or includes many core GDB types; it is the convergence point for nearly every Python integration unit.
- Integration role: enforces local conventions. Examples visible here: never call raw `PyObject_CallMethod` or `PyType_Ready`; use `gdbpy_type_ready` so types are also registered in the right module; use `gdbpy_enter` to establish GIL, active extension language, ambient architecture, and error preservation.
- Risks: this header encodes many policy decisions as compile-time poisoning and wrappers, so misuse bypassing it can create subtle ABI/refcount bugs; `gdbpy_initialize_file::initialize_all` optionally reverses init order via environment variable, which affects all Python subsystem registration; registry templates assume tracked Python objects can be invalidated by simply nulling their backing pointer unless a custom invalidator is supplied.
- Study notes: this is the best file to map subsystem boundaries. The extern list shows major extension surfaces: values, frames, xmethods, varobjs, MI serialization, program spaces, architectures, and ownership registries.

## `sources/binutils-gdb/gdb/python/python-limited-api-missing.h`
- Purpose: declares Python C-API symbols that GDB needs but that are missing from the Python limited API, gated under `#ifdef Py_LIMITED_API`.
- Important symbols: forward declaration of `PyInitConfig` and PEP-741 configuration functions (`PyInitConfig_Create/Free/SetInt/SetStr/GetError/GetExitCode`, `Py_InitializeFromInitConfig`), `PyOS_ReadlineFunctionPointer`, and `PyRun_InteractiveLoop`.
- Configuration/behavior: only active when building against the limited API; wrapped in `extern "C"` for C++ linkage correctness.
- Dependencies: depends on `Python.h` having already been included; this file is pulled from `python-internal.h`.
- Integration role: fills declaration gaps so the rest of GDB’s Python initialization/readline code can compile against limited-API builds without scattering ad hoc declarations.
- Risks/study notes: purely declarative, so ABI correctness depends on these prototypes matching the actual Python runtime; because this is a workaround header, version drift in the limited API is the main maintenance concern visible from this file.

## `sources/binutils-gdb/gdb/python/python-traits.h`
- Purpose: defines type traits used to validate whether C++ structs used as custom Python object payloads are safe to allocate with `PyObject_New`.
- Important symbols: `gdb::is_python_allocatable<T>` and convenience variable template `is_python_allocatable_v<T>`.
- Behavior: the trait requires `std::is_trivially_destructible_v<T>` and `std::is_trivially_copyable_v<T>`; the comment explains why trivial default construction is not the actual criterion and gives `frame_info_ptr` as a motivating unsafe example.
- Dependencies: standard type traits only, inside namespace `gdb`.
- Integration role: multiple Python object structs in this subset use `static_assert (gdb::is_python_allocatable_v<...>)` to prevent embedding types whose constructors/destructors have side effects that CPython allocation/copying would skip.
- Risks/study notes: this is a compile-time safety net, not a runtime guarantee; safe usage still depends on callers manually initializing any non-POD fields after `PyObject_New`, but it prevents the most dangerous category of hidden-constructor/hidden-destructor bugs.
