## `sources/binutils-gdb/gdb/python/py-all-events.def`
- X-macro inventory for Python event registries. `GDB_PY_DEFINE_EVENT(name)` is expanded by includers to declare or instantiate per-event slots.
- Enumerates the event channels exposed under `gdb.events`, including lifecycle, inferior/thread, breakpoint, connection, progspace, TUI, and corefile notifications.
- Integration role: shared single source of truth for registry fields in [`py-events.h`] and module population in [`py-evts.c`].
- Risk/study note: adding or renaming an event here changes the public Python event surface and must stay aligned with actual event type objects and emitters elsewhere.

## `sources/binutils-gdb/gdb/python/py-arch.c`
- Implements `gdb.Architecture`, a cached Python wrapper around `gdbarch*`, with conversion helpers `arch_object_to_gdbarch`, `gdbarch_to_arch_object`, and validity guard `ARCHPY_REQUIRE_VALID`.
- Main API: `name()`, `disassemble()`, `registers()`, `register_groups()`, `integer_type()`, `void_type()`, plus `gdbpy_all_architecture_names()`. `disassemble()` returns dicts with `"addr"`, `"asm"`, `"length"`.
- Dependencies: `gdbarch`, BFD arch info, builtin types, register iterators, `gdb_print_insn`, Python helper wrappers from `python-internal.h`.
- Integration role: architecture bridge for Python scripts, reused by disassembly and type construction paths.
- Risks/study notes: `disassemble()` assumes `gdb_print_insn` advances PC; a zero-length instruction would stall the loop. Integer type support is limited to hardcoded bit widths.

## `sources/binutils-gdb/gdb/python/py-auto-load.c`
- Adds Python-specific auto-load controls for script loading from executables/shared libraries.
- Important symbols: `auto_load_python_scripts`, `gdbpy_auto_load_enabled`, `show_auto_load_python_scripts`, `info_auto_load_python_scripts`, and initializer `gdbpy_initialize_auto_load`.
- Dependencies: GDB CLI command registration (`add_setshow_boolean_cmd`, `add_cmd`, `add_info`), auto-load framework, `extension_language_python`.
- Integration role: hooks Python extension loading into GDB’s generic auto-load policy and exposes `set/show/info auto-load python-scripts`.
- Risk/study note: source explicitly flags security implications for untrusted inferiors; deprecated aliases are still supported and must remain behaviorally identical.

## `sources/binutils-gdb/gdb/python/py-block.c`
- Implements `gdb.Block` and `gdb.BlockIterator`, wrapping symbol blocks plus iteration over contained symbols.
- Important mechanics: `block_to_block_object` caches one Python object per `(objfile, block)` in an `htab`; invalidation occurs via `block_object_del` when the objfile registry is cleared. Access is guarded by `BLPY_REQUIRE_VALID`.
- Exposed API includes attributes like `start`, `end`, `ranges`, `function`, `superblock`, `global_block`, `static_block`, `subblocks`, `is_static`, `is_global`; mapping lookup `block["name"]`; iterator protocol over symbols.
- Dependencies: `block`, `symtab`, `dictionary`, objfile registry, symbol conversion helpers, Python type machinery.
- Integration role: lets Python introspect lexical scopes and symbols while preserving object identity across repeated lookups.
- Risks/study notes: equality/hash are by Python object identity, not structural block identity. `subblocks` scans the whole blockvector of the CU, so repeated use may be relatively expensive.

## `sources/binutils-gdb/gdb/python/py-bpevent.c`
- Tiny helper for constructing `gdb.BreakpointEvent` stop events.
- Core symbol: `create_breakpoint_event_object`, which starts from `create_stop_event_object` and attaches `"breakpoint"` and `"breakpoints"` attributes.
- Dependencies: `py-stopevent.h`, generic event attribute helper `evpy_add_attribute`.
- Integration role: standardizes payload shape for breakpoint stop notifications.
- Risk/study note: correctness depends on caller passing already-owned/new references for the breakpoint list and first breakpoint object.

## `sources/binutils-gdb/gdb/python/py-breakpoint.c`
- Major binding for `gdb.Breakpoint` and `gdb.BreakpointLocation`, including creation, mutation, event emission, and Python-defined stop conditions.
- Important symbols/config: `gdbpy_breakpoint_object`, `gdbpy_breakpoint_location_object`, `bppy_pending_object` handshake during constructor-created breakpoint installation, `stop_func = "stop"`, `pybp_debug`, live-count `bppy_live`, breakpoint/watchpoint constant tables.
- Exposed API covers validity, enable/disable, silence, thread/inferior/task scoping, ignore/hit counts, location/expression/condition/commands, type/visibility/temporary/pending flags, locations list, deletion, and location-specific fields like `address`, `source`, `function`, `thread_groups`.
- Dependencies: core breakpoint subsystem, CLI command parsing/command lists, observer framework, extension-language condition handling, Ada task validation, architecture/location parsing, event registry emission.
- Integration role: central Python-facing breakpoint object model, plus observers that attach/detach Python objects for native breakpoint lifecycle and emit `breakpoint_created/deleted/modified`.
- Risks/study notes: `local_setattro` enforces mutual exclusion between Python `stop` and other breakpoint conditions, so custom subclasses must respect that policy. Lifetime is subtle: location validity is checked by comparing owner breakpoint pointer against `bp_loc->owner`.

## `sources/binutils-gdb/gdb/python/py-cmd.c`
- Implements `gdb.Command`, allowing Python objects to register GDB CLI commands and optional completion behavior.
- Important pieces: `cmdpy_object`, completer table `completers[]`, `cmdpy_function` dispatch to Python `invoke`, `cmdpy_completer_helper`, `gdbpy_parse_command_name`, `cmdpy_init`, and utility `gdbpy_string_to_argv`.
- Dependencies: CLI command decode/registration, completer API, charset conversion, docstring cleanup helpers, Python attribute lookups for `invoke` and `complete`.
- Integration role: bridges Python subclasses into GDB’s command tree, including multiword commands and prefix-command support.
- Risks/study notes: completion may call Python twice for TAB completion because break-char discovery and actual completion are separate passes. Prefix commands without `invoke` fall back to native prefix behavior, which changes UX semantics.

## `sources/binutils-gdb/gdb/python/py-color.c`
- Implements `gdb.Color`, a Python wrapper over `ui_file_style::color`.
- Important API: constructor accepts `None`, indexed integer, RGB tuple, or color string; dynamic attributes via `get_attr` expose `colorspace`, `is_none`, `is_indexed`, `is_direct`, `index`, `components`; method `escape_sequence(is_foreground)`.
- Dependencies: `ui_file_style::color`, CLI styling/color parsing (`parse_var_color`, `term_cli_styling`), Python conversion helpers.
- Integration role: lets Python scripts construct and inspect terminal styling objects compatible with GDB’s UI styling subsystem.
- Risks/study notes: constructor has strict type/space matching rules, especially RGB tuples requiring `COLORSPACE_RGB_24BIT`. Escape sequence generation returns empty string when terminal styling is disabled.

## `sources/binutils-gdb/gdb/python/py-color.h`
- Header for the color binding.
- Declares the narrow API surface: `create_color_object`, `gdbpy_is_color`, `gdbpy_get_color`.
- Dependencies: `python-internal.h` and `ui-style.h`.
- Integration role: shared bridge so other Python-binding code can traffic in `gdb.Color` without knowing the internal object layout.
- Study note: this header intentionally exposes only conversion helpers, not constructor or attribute semantics.

## `sources/binutils-gdb/gdb/python/py-connection.c`
- Implements `gdb.TargetConnection` and subtype `gdb.RemoteTargetConnection`, wrapping `process_stratum_target*`.
- Important symbols: `connection_object`, cache `all_connection_objects`, `target_to_connection_object`, `gdbpy_connections`, observer callback `connpy_connection_removed`, and remote-only `send_packet`.
- Dependencies: inferior/target stack, remote protocol support, connection-removed observer, event framework, target switching helpers.
- Integration role: exposes active target connections to Python, preserves one wrapper per target, emits `connection_removed`, and gives remote connections a low-level packet escape hatch.
- Risks/study notes: object validity is pointer-based and flips to invalid on target removal. `send_packet` only accepts non-empty bytes/ASCII strings and temporarily switches current target context, so misuse is potentially disruptive.

## `sources/binutils-gdb/gdb/python/py-continueevent.c`
- Emits `gdb.ContinueEvent` objects for resume/continue operations.
- Main flow: `create_continue_event_object(ptid)` builds a thread-aware event via `py_get_event_thread` and `create_thread_event_object`; `emit_continue_event` sends it to `gdb_py_events.cont`.
- Dependencies: `py-event.h`, thread/PTID support.
- Integration role: one of the small event emitters wiring core execution state changes into Python listeners.
- Study note: thread payload is mode-dependent per surrounding event framework comments; in non-stop mode it can be thread-specific.

## `sources/binutils-gdb/gdb/python/py-corefile.c`
- Implements `gdb.Corefile`, `gdb.CorefileMappedFile`, and `gdb.CorefileMappedFileRegion`, with caching per inferior and invalidation on corefile change or inferior deletion.
- Important symbols: `corefile_object`, registry key `cfpy_inferior_corefile_data_key`, `gdbpy_core_file_from_inferior`, validity helper `cfpy_corefile_object_is_valid`, lazy cache `mapped_files`, observer callback `cfpy_corefile_changed`.
- Dependencies: inferior/progspace/corefile APIs, core mapping reader `gdb_read_core_file_mappings`, event emission, dict-wrapper support.
- Integration role: provides Python access to loaded corefile identity and mapping metadata, and emits `corefile_changed`.
- Risks/study notes: mapped-file data is cached per `Corefile` object; once invalidated the object remains but becomes unusable. Method docstring says “list of tuples”, but implementation returns tuples of typed objects, so docs and ABI surface are slightly out of sync.

## `sources/binutils-gdb/gdb/python/py-dap.c`
- Registers a `dap` interpreter implemented in Python via module `gdb.dap`.
- Important symbols: `dap_interp` subclass of `interp`, helper `call_dap_fn`, methods `do_init` and `pre_command_loop`, factory registration in `INIT_GDB_FILE(py_interp)`.
- Dependencies: interpreter framework, `cli_ui_out`, Python import/call helpers, `current_ui`.
- Integration role: thin C++ bootstrap that hands control to Python for Debug Adapter Protocol behavior.
- Risks/study notes: guarded by `PY_VERSION_HEX >= 0x03050000` and `CXX_STD_THREAD`; no-thread builds hard-fail at runtime for DAP. `exec()` intentionally ignores commands.

## `sources/binutils-gdb/gdb/python/py-disasm.c`
- Implements the Python disassembler bridge: `gdb.disassembler.DisassembleInfo`, `DisassemblerResult`, abstract `DisassemblerPart`, and concrete text/address part objects, plus the C++ hook `gdbpy_print_insn`.
- Important mechanics: global fast-path flag `python_print_insn_enabled`; `gdbpy_disassembler` adapts libopcodes callbacks into Python-visible parts; `scoped_invalidate_disasm_info` invalidates all copied `DisassembleInfo` objects after a request; `builtin_disassemble` routes back into native disassembly with overridable memory reads.
- Dependencies: libopcodes `disassemble_info`, GDB architecture/progspace/printing, Python buffer protocol, exception translation, `_gdb.disassembler` module creation.
- Integration role: extensibility point allowing Python to fully replace or augment instruction rendering while still delegating to the built-in disassembler when desired.
- Risks/study notes: lifetime/validity is intentionally short; caching `DisassembleInfo` outside the callback yields invalid objects. `read_memory_func` stores non-`MemoryError` Python exceptions for later restoration. Visible defect risk: `disasm_text_part_object_type.tp_basicsize` is set to `sizeof (disasm_text_part_object_type)` instead of `sizeof (disasm_text_part_object)`, which looks like a layout bug in object allocation metadata.

## `sources/binutils-gdb/gdb/python/py-event-types.def`
- X-macro definition list for Python event *types*, separate from event registries.
- Each entry provides internal name, Python class name, docstring, and base type, e.g. `breakpoint -> BreakpointEvent : stop_event_object_type`.
- Integration role: shared catalog for declaring/generated event `PyTypeObject`s in a consistent way across the event subsystem.
- Risk/study note: registry names in `py-all-events.def` and type names here are related but not identical; additions need coordination across emitters, registries, and generated classes.

## `sources/binutils-gdb/gdb/python/py-event.c`
- Core event-object implementation: allocation, dictionary-backed attributes, and listener dispatch.
- Important symbols: `event_object` type, `create_event_object`, `evpy_add_attribute`, `evpy_emit_event`, `evpy_dealloc`.
- Dependencies: event registry type from `py-events.h`, dict-wrapper helpers, Python callback invocation.
- Integration role: common substrate for all concrete event objects and all event emissions.
- Risks/study notes: `evpy_emit_event` deliberately keeps iterating after callback failures, printing stacks but not aborting the broadcast. It snapshots the callback list first to tolerate disconnects during iteration.

## `sources/binutils-gdb/gdb/python/py-event.h`
- Public header for the event subsystem.
- Declares all event `PyTypeObject`s via `py-event-types.def`, emit helpers (`emit_continue_event`, `emit_exited_event`, `emit_memory_changed_event`, etc.), base `event_object`, and utility helpers like `create_event_object`, `py_get_event_thread`, `evpy_add_attribute`.
- Dependencies: `py-events.h`, inferior/thread/core command types, `python-internal.h`.
- Integration role: umbrella API used by individual emitter files and event-type implementations.
- Study note: this is the contract layer; most event files are tiny because the shared creation/dispatch helpers are centralized here.

## `sources/binutils-gdb/gdb/python/py-events.h`
- Defines the registry-side event model rather than event payload objects.
- Important symbols: `eventregistry_object` holding `callbacks`, singleton `events_object gdb_py_events`, and per-registry fields generated from `py-all-events.def`.
- Dependencies: `command.h`, `python-internal.h`, inferior types.
- Integration role: global bookkeeping for `gdb.events.*` registries and module object storage.
- Study note: `events_object` is the central singleton tying together the Python `_gdbevents` module and C++ emitter entry points.

## `sources/binutils-gdb/gdb/python/py-evtregistry.c`
- Implements `gdb.EventRegistry`, the listener container behind `gdb.events.*`.
- Main API: `connect`, `disconnect`, `create_eventregistry_object`, `evregpy_no_listeners_p`; global `gdb_py_events` instance lives here.
- Dependencies: Python list operations, `py-events.h`, generic type setup.
- Integration role: lightweight observer list used by all event emitters to check for listeners and dispatch callbacks.
- Risks/study notes: `disconnect` silently succeeds if the function is absent. No deduplication is enforced, so repeated `connect` calls can register the same callable multiple times.

## `sources/binutils-gdb/gdb/python/py-evts.c`
- Builds the `_gdbevents` Python module and populates it with one `EventRegistry` per name from `py-all-events.def`.
- Important symbols: `EventModuleDef`, `add_new_registry`, `gdbpy_events_mod_func`.
- Dependencies: registry constructor from `py-evtregistry.c`, global `gdb_py_events`.
- Integration role: module bootstrap that materializes the Python-visible `gdb.events` namespace backend.
- Study note: this file only creates registries; payload types and actual emission logic live elsewhere.

## `sources/binutils-gdb/gdb/python/py-exitedevent.c`
- Emits `gdb.ExitedEvent` objects when an inferior exits.
- Important flow: `create_exited_event_object` optionally adds `exit_code`, always adds `inferior`; `emit_exited_event` checks listeners then dispatches.
- Dependencies: generic event helpers, inferior-to-Python conversion.
- Integration role: small, focused bridge from inferior exit notifications into Python observers.
- Study note: exit code is optional by design, so Python consumers must handle events with only an `inferior` attribute.
