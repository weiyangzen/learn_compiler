## `sources/binutils-gdb/gdb/python/lib/gdb/command/missing_files.py`
- Purpose: defines `info/enable/disable missing-{debug,objfile}-handler` commands for inspecting and toggling Python-visible missing-file handlers across global and progspace loci.
- Important symbols/config: `validate_regexp`, `parse_missing_file_command_args`, `InfoMissingFileHandlers`, `do_enable_handler`, and per-type command classes; command names are generated from `handler_type` (`debug`, `objfile`) and registered at import time.
- Dependencies/integration/risks: depends on `gdb.missing_file_handlers`, `progspace.missing_file_handlers`, `gdb._filter_missing_file_handlers`, `gdb.Style("filename")`; regexes are matched with `re.match` semantics, so filtering is prefix-based unless callers anchor explicitly, and the current progspace can be listed twice when `progspace` and filename regexes both match.

## `sources/binutils-gdb/gdb/python/lib/gdb/command/pretty_printers.py`
- Purpose: implements `info/enable/disable pretty-printer`, covering global, current progspace, and objfile printer registries, including subprinters.
- Important symbols/config: `parse_printer_regexps` parses `OBJECT-REGEXP` plus `printer;subprinter`; `InfoPrettyPrinter` sorts printers by name for stable display; `do_enable_pretty_printer_1` preserves subprinter state when toggling a collection printer.
- Dependencies/integration/risks: uses `gdb.pretty_printers`, `progspace.pretty_printers`, `objfile.pretty_printers`, `gdb.Style`; counts subprinters individually for summaries, but enable/disable semantics are subtle when a printer has subprinters and only some are toggled, and function-style legacy printers may lack `enabled`/`name`.

## `sources/binutils-gdb/gdb/python/lib/gdb/command/prompt.py`
- Purpose: exposes `set/show extended-prompt` as a `gdb.Parameter` that rewrites the prompt using `gdb.prompt` substitutions.
- Important symbols/config: `_ExtendedPrompt` stores raw `value`, lazily installs `gdb.prompt_hook` on first set, and extends its help text with `gdb.prompt.prompt_help()`.
- Dependencies/integration/risks: depends on `gdb.prompt.substitute_prompt`; once the hook is installed it remains active, returning `None` when unset to fall back to default prompt behavior.

## `sources/binutils-gdb/gdb/python/lib/gdb/command/type_printers.py`
- Purpose: provides `info/enable/disable type-printer` commands over objfile, progspace, and global type-printer lists.
- Important symbols/config: `InfoTypePrinter` prints enabled state; `_EnableOrDisableCommand` searches by exact printer name, toggles `.enabled`, and implements completion via prefix matching.
- Dependencies/integration/risks: operates on `objfile.type_printers`, `gdb.current_progspace().type_printers`, and `gdb.type_printers`; names are global across all loci for the command surface, so duplicate names can toggle multiple printers and ambiguity is intentional.

## `sources/binutils-gdb/gdb/python/lib/gdb/command/unwinders.py`
- Purpose: defines `info/enable/disable unwinder` commands for global, progspace, and objfile frame unwinders.
- Important symbols/config: `parse_unwinder_command_args`, `InfoUnwinder`, `do_enable_unwinder`, and enable/disable command classes; enable/disable reports affected counts.
- Dependencies/integration/risks: works with `gdb.frame_unwinders`, `progspace.frame_unwinders`, `objfile.frame_unwinders`; `do_enable_unwinder` explicitly calls `gdb.invalidate_cached_frames()` only when something changed, but `gdb.unwinder.Unwinder.enabled` setter already invalidates too, so cache invalidation is duplicated across APIs.

## `sources/binutils-gdb/gdb/python/lib/gdb/command/xmethods.py`
- Purpose: implements `info/enable/disable xmethod` for matcher registries and optionally individual methods managed by a matcher.
- Important symbols/config: `parse_xm_command_args` accepts `locus` plus `matcher;xmethod`; `get_global_method_matchers` / `get_method_matchers_in_loci` collect matching registries; `set_xm_status1` toggles matcher `.enabled` or per-method `.enabled` depending on whether a method regex was supplied.
- Dependencies/integration/risks: uses `gdb.xmethods`, `progspace.xmethods`, `objfile.xmethods`, and `gdb.Style("filename")`; per-method toggling assumes `matcher.methods` exists and that matcher `match` implementations respect method `.enabled`, which is convention rather than enforced here.

## `sources/binutils-gdb/gdb/python/lib/gdb/dap/__init__.py`
- Purpose: DAP package entrypoint that imports all request-handler modules for registration side effects and bootstraps the DAP server/interpreter hooks.
- Important symbols/config: `run()` rewires stdio, disables pagination, forces full Python stack printing, and creates global `server = Server(...)`; `pre_command_loop()` starts the DAP thread once and logs version/configuration.
- Dependencies/integration/risks: relies on `startup` being imported first and on module import side effects from `.breakpoint`, `.bt`, `.launch`, etc.; the descriptor juggling (`dup`, `dup2`, pipe, `/dev/null`) is central ABI/runtime plumbing and is sensitive to host FD semantics, especially on Windows vs Unix.

## `sources/binutils-gdb/gdb/python/lib/gdb/dap/breakpoint.py`
- Purpose: implements DAP breakpoint requests plus breakpoint-created/changed/removed event forwarding.
- Important symbols/config: `_breakpoint_map` memoizes breakpoints by kind/spec for DAP “replace full set” semantics; `_set_breakpoints` reuses compatible breakpoints while reapplying `condition` and `hitCondition`; `_PrintBreakpoint` implements DAP logpoints by interpolating `{expr}` fragments on stop.
- Dependencies/integration/risks: uses `gdb.Breakpoint`, breakpoint events, MI `-catch-*` for exception breakpoints, `parse_and_eval`, `make_source`, and request/capability decorators; mutates spec dicts in place via `_remove_entries`, treats “no objfiles yet” as pending, only reports the first location of multi-location breakpoints, and exception-breakpoint handling depends on MI result shape.

## `sources/binutils-gdb/gdb/python/lib/gdb/dap/bt.py`
- Purpose: serves DAP `stackTrace`, formatting frame names, parameters, line/module decorations, and instruction-pointer references.
- Important symbols/config: `_compute_parameters` builds parameter text controlled by `StackFrameFormat`; `_backtrace` uses `dap_frame_generator` and `apply_format`; `check_stack_frame` normalizes optional format keys.
- Dependencies/integration/risks: depends on `.frames`, `.modules`, `.scopes.symbol_value`, `.state.set_thread`, `.sources.make_source`; omits `totalFrames` intentionally for incremental loading, and frame name rendering mixes user-facing text with protocol fields, so formatting choices here directly affect client UI behavior.

## `sources/binutils-gdb/gdb/python/lib/gdb/dap/completions.py`
- Purpose: implements DAP `completions` by delegating to GDB MI `-complete`.
- Important symbols/config: converts client column/line via `import_column`/`import_line`, optionally selects a frame, slices the current line prefix, then maps MI `completion`/`matches` into DAP targets.
- Dependencies/integration/risks: uses `.frames.select_frame`, `.startup.exec_mi_and_log`, and completion trigger capabilities `[" ", "."]`; assumes `text.splitlines()[line - 1]` exists when `text` is non-empty, so malformed line indexes from the client would surface as Python exceptions.

## `sources/binutils-gdb/gdb/python/lib/gdb/dap/disassemble.py`
- Purpose: implements DAP `disassemble`, enriching raw disassembly with labels and source/line metadata.
- Important symbols/config: `_BlockTracker` caches symbol labels per PC by walking blocks/superblocks and inspecting `SYMBOL_LOC_LABEL`; `disassemble()` uses selected frame architecture if possible, otherwise inferior architecture, and returns instruction bytes via `read_memory`.
- Dependencies/integration/risks: depends on `gdb.block_for_pc`, `gdb.find_pc_line`, `gdb.selected_inferior`, and `.sources.make_source`; instruction slicing is done after requesting `instructionOffset + instructionCount`, so large offsets increase work, and label resolution is single-valued even if multiple symbols share an address.

## `sources/binutils-gdb/gdb/python/lib/gdb/dap/evaluate.py`
- Purpose: handles DAP `evaluate`, `variables`, `setExpression`, and `setVariable`, bridging expressions and variable references into DAP objects.
- Important symbols/config: `_evaluate` / `_eval_for_hover` choose frame/global context and apply output formatting; `_repl` executes arbitrary GDB commands; `EvaluateResult` and `_SetResult` wrap values as `VariableReference` objects.
- Dependencies/integration/risks: uses `.frames.select_frame`, `.startup.parse_and_eval`, `.varref` lookup/format machinery, and GDB writable-parameter guards for hover; `repl` is intentionally side-effectful while hover is locked down, and assignment APIs trust expression lookup to yield assignable lvalues.

## `sources/binutils-gdb/gdb/python/lib/gdb/dap/events.py`
- Purpose: central DAP event bridge for process/thread/module/continued/stopped/exited behavior plus stop-reason normalization.
- Important symbols/config: `inferior_running` is the global “running” bit used by request gating; `expect_process`, `expect_stop`, and `exec_and_expect_stop` coordinate command-driven event sequencing; `stop_reason_map` maps GDB stop reasons to DAP reasons.
- Dependencies/integration/risks: subscribes broadly to `gdb.events.*`, emits via `.server.send_event`, and coordinates with `.modules`, `.scopes`, `.startup`; several globals are intentionally racy across threads, `_on_stop` assumes `event.details["reason"]` is mappable when present, and infcall/corefile special cases exist to avoid duplicate or malformed stop events.

## `sources/binutils-gdb/gdb/python/lib/gdb/dap/frames.py`
- Purpose: assigns stable DAP frame IDs per stop and memoizes frame iteration per thread.
- Important symbols/config: `_all_frames`, `_iter_map`, and `thread_ids` persist frame identity; `_frame_id_generator` walks `gdb.frames.frame_iterator`, preserving elided-frame metadata; `dap_frame_generator` filters/limits according to `includeAll`, `frame_low`, and `levels`.
- Dependencies/integration/risks: depends on `gdb.events.cont` to invalidate caches and on `.state.set_thread` when resolving a frame ID across threads; IDs are only stable within a stopped epoch, and memoization assumes linear consumption patterns.

## `sources/binutils-gdb/gdb/python/lib/gdb/dap/globalvars.py`
- Purpose: builds DAP scope objects for static/global variables associated with a frame’s compilation unit.
- Important symbols/config: `_Globals` subclasses `BaseReference`; `get_global_scope` starts from `frame.inferior_frame().block().static_block`, walks superblocks, filters `sym.is_variable and not sym.is_artificial`, and memoizes by block object.
- Dependencies/integration/risks: uses `.sources.make_source`, `.varref.BaseReference`, and clears cache on `gdb.events.cont`; returned symbol ordering follows block iteration order, and scope aggregation spans static plus enclosing/global blocks without deduplication.

## `sources/binutils-gdb/gdb/python/lib/gdb/dap/io.py`
- Purpose: low-level JSON-RPC framing for DAP input/output streams.
- Important symbols/config: `read_json` parses `Content-Length` headers and returns decoded JSON or `None` on EOF/error; `start_json_writer` spawns a thread that assigns monotonically increasing `seq` numbers to outbound objects.
- Dependencies/integration/risks: depends on `.startup.start_thread` and logging helpers; header parsing ignores unknown headers, assumes a valid `Content-Length` appears before the blank line, and treats `OSError` as EOF.

## `sources/binutils-gdb/gdb/python/lib/gdb/dap/launch.py`
- Purpose: implements DAP `launch`, `attach`, and `configurationDone`, with launch/attach deferred until configuration is complete.
- Important symbols/config: `_LaunchOrAttachDeferredRequest` stores the pending action globally in `_launch_or_attach_promise`; `escape_filename` quotes for CLI `file`/`core-file`; `launch()` sets cwd/program/args/env and later runs `start`, `starti`, or `run`; `attach()` supports `pid`, `target remote`, or `coreFile`.
- Dependencies/integration/risks: coordinates with `.events.expect_process/expect_stop/exec_and_expect_stop`, `.server.DeferredRequest`, and `.startup`; only one launch/attach can be pending, quoting is command-string based rather than argument-vector based, and the split between setup and actual run is chosen to keep responses timely rather than strictly ordered with events.

## `sources/binutils-gdb/gdb/python/lib/gdb/dap/locations.py`
- Purpose: implements DAP `breakpointLocations` by querying source lines from MI.
- Important symbols/config: decodes source path, imports line numbers, calls `-symbol-list-lines`, filters to the requested inclusive line range, and returns sorted unique lines.
- Dependencies/integration/risks: depends on `.sources.decode_source`, `.server` line conversion helpers, and `.startup.exec_mi_and_log`; only line positions are reported, not columns or multiple locations per line.

## `sources/binutils-gdb/gdb/python/lib/gdb/dap/memory.py`
- Purpose: implements DAP `readMemory` and `writeMemory`.
- Important symbols/config: `read_memory` base64-encodes `gdb.selected_inferior().read_memory`; `write_memory` base64-decodes and writes directly to inferior memory.
- Dependencies/integration/risks: uses `.server.request/capability` and `.startup.DAPException`; error handling is asymmetric (`readMemory` wraps `MemoryError`, `writeMemory` does not), and no partial-read metadata is returned.

## `sources/binutils-gdb/gdb/python/lib/gdb/dap/modules.py`
- Purpose: implements DAP module enumeration and module event object construction from GDB objfiles.
- Important symbols/config: `module_id` and `make_module` use `objfile.username` as both stable ID and display name; `is_module` filters out invalid objfiles and separate-debug-owner objfiles.
- Dependencies/integration/risks: used directly by `events.py` and `bt.py`; the `modules` request supports paging by slice indices only, and module identity depends on `username`, not filename/build-id.

## `sources/binutils-gdb/gdb/python/lib/gdb/dap/next.py`
- Purpose: implements DAP stepping/continue requests: `next`, `stepIn`, `stepOut`, and `continue`.
- Important symbols/config: `_handle_thread_step` selects the target thread and best-effort sets `scheduler-locking on/off`; `stepOut` uses `finish &`, while continue/step commands go through `exec_and_expect_stop`.
- Dependencies/integration/risks: depends on `.events`, `.state.set_thread`, `.startup.exec_and_log`; single-thread stepping is target-dependent, failure to set scheduler locking downgrades guarantees, and `finish &` relies on selected-frame state.

## `sources/binutils-gdb/gdb/python/lib/gdb/dap/pause.py`
- Purpose: minimal DAP `pause` implementation.
- Important symbols/config: issues `interrupt -a` through `exec_and_expect_stop(..., True)` and declares `response=False`, `expect_stopped=False`.
- Dependencies/integration/risks: behavior is coupled to `events._expected_pause` so SIGINT/SIGSTOP can be translated to DAP reason `pause`.

## `sources/binutils-gdb/gdb/python/lib/gdb/dap/scopes.py`
- Purpose: serves DAP `scopes`, creating reusable argument/local/register/global/return-value scope references per frame.
- Important symbols/config: `frame_to_scope` caches scopes per DAP frame ID; `symbol_value` normalizes synthetic vs direct symbol values and selects the frame to get language-sensitive behavior; `_FinishScopeReference` exposes `_last_return_value` from a prior `finish`.
- Dependencies/integration/risks: integrates `.frames`, `.globalvars`, `.varref`, `.sources`, and `gdb.events.cont`; `has_return_value` is hard-coded to `frameId == 0`, so it assumes the top frame gets the finish value, and cached scopes survive until the inferior resumes.

## `sources/binutils-gdb/gdb/python/lib/gdb/dap/server.py`
- Purpose: the core DAP runtime: request registry, capability registry, threading, cancellation, event deferral, request dispatch, and server lifecycle.
- Important symbols/config: `request` and `capability` decorators register handlers and wrap them for thread affinity and stopped-state checks; `DeferredRequest` supports delayed replies; `CancellationHandler` tracks in-flight/deferred requests and uses `gdb.interrupt()` for gdb-thread cancellation; `send_gdb`/`send_gdb_with_response` bridge to the GDB thread.
- Dependencies/integration/risks: depends on `.io`, `.startup`, `gdb.post_event`, and broad cross-module globals like `events.inferior_running`; this is the main concurrency-critical module, with multiple shared-state locks, deferred-event queues, cancellation heap behavior, and client line/column numbering state all concentrated here.

## `sources/binutils-gdb/gdb/python/lib/gdb/dap/sources.py`
- Purpose: normalizes DAP `Source` objects, tracks synthetic `sourceReference` IDs, and implements `loadedSources` and `source`.
- Important symbols/config: `make_source` caches by full path and allocates `sourceReference` only when `os.path.exists(fullname)` is false; `decode_source` resolves either `path` or previously issued `sourceReference`.
- Dependencies/integration/risks: depends on MI `-file-list-exec-source-files` and local filesystem reads; source references are only issued for missing/unavailable paths, and `source()` reads the decoded file directly without explicit encoding handling.

## `sources/binutils-gdb/gdb/python/lib/gdb/dap/startup.py`
- Purpose: foundational DAP support module for thread identity, thread spawning, logging, command execution, queue abstraction, and exception normalization.
- Important symbols/config: `DAPQueue` adapts to Python version; `DAPException` is the “expected failure” wrapper; `start_dap` enables pending breakpoints and starts the DAP thread; `in_gdb_thread` / `in_dap_thread` enforce thread affinity; `LoggingParam` and `LogLevelParam` expose `debug dap-log-file` and `debug dap-log-level`.
- Dependencies/integration/risks: imported first by the DAP package to avoid circular initialization; logging and thread wrappers are used nearly everywhere, and `exec_and_log` only wraps `gdb.error`, while other exception types propagate.

## `sources/binutils-gdb/gdb/python/lib/gdb/dap/state.py`
- Purpose: tiny state helper to select the active thread in the GDB CLI context.
- Important symbols/config: `set_thread(thread_id)` special-cases `0` to log only, otherwise runs `thread N`.
- Dependencies/integration/risks: used by stack/scopes/stepping code; thread `0` handling is effectively a no-op sentinel and callers must know whether that is acceptable.

## `sources/binutils-gdb/gdb/python/lib/gdb/dap/threads.py`
- Purpose: implements DAP `threads`.
- Important symbols/config: `_thread_name` prefers `thr.name`, then `thr.details`, then `Thread #<num>` fallback; `threads()` enumerates `gdb.selected_inferior().threads()` and uses `global_num` as DAP IDs.
- Dependencies/integration/risks: depends only on `gdb` and `request`; thread listing is inferior-local, so multi-inferior semantics are intentionally not expanded here.

## `sources/binutils-gdb/gdb/python/lib/gdb/dap/typecheck.py`
- Purpose: lightweight runtime argument checker for DAP request handlers and helper rewrite functions.
- Important symbols/config: `_check_instance` supports plain types plus `Mapping`, `Sequence`, and `Union`; `type_check` inspects annotations and validates only provided kwargs.
- Dependencies/integration/risks: relies on `typing.get_origin/get_args`, so it no-ops on older Python lacking them; unsupported type forms raise `TypeError`, and return types are ignored.

## `sources/binutils-gdb/gdb/python/lib/gdb/dap/varref.py`
- Purpose: represents DAP variable/scope object references, child enumeration, pretty-printer-backed value visualization, and formatting.
- Important symbols/config: `all_variables` is the pause-lifetime reference table; `BaseReference` manages child caching, name uniquing (`" #n"` suffixes), and lookup by previously exposed names; `VariableReference` wraps `gdb.Value`, uses `gdb.printing.make_visualizer`, supports assignment, child counting, `memoryReference`, and optional type emission.
- Dependencies/integration/risks: depends on `.startup`, `.server.client_bool_capability`, and GDB pretty-printer APIs; child enumeration may eagerly materialize legacy printer children, name uniquing is adapter-defined rather than source-defined, and `find_variable` uses 1-based wire IDs mapped onto a 0-based list.

## `sources/binutils-gdb/gdb/python/lib/gdb/disassembler.py`
- Purpose: Python-facing registration layer for custom disassemblers backed by `_gdb.disassembler` C++ support.
- Important symbols/config: `_disassemblers_dict` maps architecture name or `None` (global fallback) to `Disassembler` instances; `register_disassembler` updates the map and toggles `_gdb.disassembler._set_enabled`; `_print_insn` is the lookup entrypoint used by GDB.
- Dependencies/integration/risks: re-exports `_gdb.disassembler` ABI symbols and defines `maintenance info python-disassemblers`; architecture matching is by `arch.name()` string, so naming must align exactly with GDB’s architecture identifiers.

## `sources/binutils-gdb/gdb/python/lib/gdb/frames.py`
- Purpose: internal frame-filter execution pipeline used by both ordinary backtrace printing and DAP frame enumeration.
- Important symbols/config: `return_list` resolves filter registries for `all/global/progspace/objfile`; `_sort_list` merges, sorts by `priority`, and filters by `enabled`; `_frame_iterator` wraps raw frames in `FrameDecorator` or `DAPFrameDecorator`, applies registered filters, and slices forward or backward.
- Dependencies/integration/risks: depends on `gdb.FrameDecorator` and `gdb.FrameIterator`; badly implemented filters are tolerated via defaulted `priority`/`enabled`, but filter chaining still trusts each filter’s `filter()` behavior and elided-frame semantics are chosen here (“after” the eliding frame).

## `sources/binutils-gdb/gdb/python/lib/gdb/function/__init__.py`
- Purpose: package marker for GDB convenience functions.
- Important symbols/config: no executable content.
- Dependencies/integration/risks: integration is purely through sibling modules imported elsewhere; this file is a placeholder.

## `sources/binutils-gdb/gdb/python/lib/gdb/function/as_string.py`
- Purpose: defines convenience function `$_as_string(VALUE)` returning Python `str(val)`.
- Important symbols/config: `_AsString` subclasses `gdb.Function` and registers itself at import time.
- Dependencies/integration/risks: simple adapter over GDB value stringification; output follows whatever `gdb.Value.__str__`/current print settings do, not raw memory/string decoding.

## `sources/binutils-gdb/gdb/python/lib/gdb/function/caller_is.py`
- Purpose: provides stack-inspection convenience functions `$_caller_is`, `$_caller_matches`, `$_any_caller_is`, and `$_any_caller_matches`.
- Important symbols/config: each walks `gdb.selected_frame().older()` a configurable number of frames; exact-match and regex variants differ only in comparison predicate.
- Dependencies/integration/risks: depends on selected-frame state and `.name()` values; negative `nframes` is rejected, but missing frame names are not specially handled, so regex/exact comparisons against `None` may surface through underlying APIs.

## `sources/binutils-gdb/gdb/python/lib/gdb/function/strfns.py`
- Purpose: exposes string/memory helper convenience functions `$_memeq`, `$_strlen`, `$_streq`, and `$_regex`.
- Important symbols/config: `_MemEq` compares reinterpreted `char` vectors, `_StrLen` and `_StrEq` use `.string()`, and `_RegEx` compiles a Python regex against a GDB-decoded string.
- Dependencies/integration/risks: tied to current language string decoding and pointer validity; `_memeq` assumes byte-addressable `char` semantics and may fault if pointers are invalid.

## `sources/binutils-gdb/gdb/python/lib/gdb/missing_debug.py`
- Purpose: specialized wrapper API for missing debug info handlers.
- Important symbols/config: `MissingDebugHandler` subclasses `gdb.missing_files.MissingFileHandler` and specifies `__call__(objfile)` contract; `register_handler` hardcodes handler type `"debug"`.
- Dependencies/integration/risks: thin integration layer over generic missing-file support; actual handler behavior and return contracts are documented here but enforced elsewhere.

## `sources/binutils-gdb/gdb/python/lib/gdb/missing_files.py`
- Purpose: generic support for Python missing-file handlers, including name validation and registration.
- Important symbols/config: compatibility shims for `isascii`/`isalnum` on old Python; `_validate_name` enforces ASCII alnum plus `_`/`-`; `MissingFileHandler` provides validated `name` and boolean `enabled`; `register_handler` inserts `(handler_type, handler)` tuples into `locus.missing_file_handlers`.
- Dependencies/integration/risks: accepts only `handler_type in {"debug","objfile"}` and only global or `gdb.Progspace` loci; uniqueness is per `(type,name)` within a locus, and handler interface checks are shallow (`name`, `enabled`, callable `__call__` only).

## `sources/binutils-gdb/gdb/python/lib/gdb/missing_objfile.py`
- Purpose: specialized wrapper API for missing objfile handlers.
- Important symbols/config: `MissingObjfileHandler` documents `__call__(buildid, filename)` return conventions; `register_handler` delegates with handler type `"objfile"`.
- Dependencies/integration/risks: same registration semantics as missing debug handlers; this module is interface/documentation glue rather than core logic.

## `sources/binutils-gdb/gdb/python/lib/gdb/printer/__init__.py`
- Purpose: package marker for printer-related modules.
- Important symbols/config: no runtime logic.
- Dependencies/integration/risks: none visible here.

## `sources/binutils-gdb/gdb/python/lib/gdb/printing.py`
- Purpose: core pretty-printer utility layer: registration, collection printers, fallback visualizers, and builtin-printer registry.
- Important symbols/config: `PrettyPrinter` / `SubPrettyPrinter` define the expected command-visible API; `register_pretty_printer` validates, deduplicates by `name`, and prepends to search lists; `RegexpCollectionPrettyPrinter` dispatches by basic type name regex; `make_visualizer` falls back to no-op printers for strings, arrays, structs, pointers/references, and scalars.
- Dependencies/integration/risks: integrates with `gdb.default_visualizer`, `gdb.types.get_basic_type`, and DAP variable rendering via `make_visualizer`; fallback printers encode many ABI-sensitive behaviors (array ranges, enum-like indices, pointer dereference rules), so they are part of the effective debugger presentation model.

## `sources/binutils-gdb/gdb/python/lib/gdb/prompt.py`
- Purpose: library for extended-prompt substitution processing.
- Important symbols/config: `prompt_substitutions` maps escape codes like `\w`, `\f`, `\t`, `\p`, `\[`, `\]`; `_prompt_object_attr` abstracts safe attribute lookup on current frame/thread; `prompt_help()` renders dynamic help; `substitute_prompt()` parses backslash escapes with optional `{arg}`.
- Dependencies/integration/risks: depends on `gdb.selected_frame`, `gdb.selected_thread`, `gdb.parameter`, and OS cwd; malformed `{...}` syntax is silently ignored, and unknown escapes collapse to the escaped character.

## `sources/binutils-gdb/gdb/python/lib/gdb/ptwrite.py`
- Purpose: manages per-thread Intel PTWRITE filter objects and trace invalidation when filter policy changes.
- Important symbols/config: `_ptwrite_filter` caches filters by `thread.ptid`; `register_filter_factory` validates a callable-or-None factory, clears all existing traces, resets cache, and stores the factory; `get_filter` lazily instantiates a filter for the current thread.
- Dependencies/integration/risks: depends on `gdb.current_recording`, inferior/thread iteration, and `thread_exited` events; changing the factory is globally disruptive because it clears traces for all threads/all inferiors to force re-decoding.

## `sources/binutils-gdb/gdb/python/lib/gdb/styling.py`
- Purpose: optional syntax-highlighting helpers for source and disassembly output using Pygments.
- Important symbols/config: when Pygments is available, `colorize` picks lexer by language or filename and returns bytes in host charset; `colorize_disasm` uses cached asm/nasm lexers plus `HandleNasmComments` to reinterpret NASM `#` comments; on import failure, both functions degrade to returning `None`.
- Dependencies/integration/risks: soft-depends on multiple Pygments components and `gdb.parameter("disassembly-flavor")`; all highlighting failures are swallowed, so callers must tolerate `None`/uncolored output.

## `sources/binutils-gdb/gdb/python/lib/gdb/types.py`
- Purpose: utilities for GDB `Type` handling plus registration/execution of type printers.
- Important symbols/config: `get_basic_type` strips refs/rvalue refs/typedefs/qualifiers; `has_field` recursively checks base classes; `make_enum_dict` extracts enum constants; `deep_items` recursively traverses anonymous fields; `TypePrinter` is the expected interface and `get_type_recognizers` assembles enabled recognizers in objfile→progspace→global order.
- Dependencies/integration/risks: integrates with `gdb.type_printers` and `ptype`-style type recognition; `register_type_printer` does no deduplication/validation beyond choosing global vs local locus.

## `sources/binutils-gdb/gdb/python/lib/gdb/unwinder.py`
- Purpose: Python-side base API for custom unwinders and their registration.
- Important symbols/config: `Unwinder` validates string `name`, exposes boolean `enabled` whose setter invalidates cached frames, and requires `__call__(pending_frame)`; `FrameId` is the Python representation used when constructing unwind info; `register_unwinder` prepends into `frame_unwinders` with optional replace.
- Dependencies/integration/risks: accepts global, `gdb.Objfile`, or `gdb.Progspace` loci; name uniqueness is per locus, and cache invalidation happens on both enable toggles and registrations.

## `sources/binutils-gdb/gdb/python/lib/gdb/xmethod.py`
- Purpose: core Python API for xmethods: descriptors, matchers, workers, a simple regex-based matcher helper, and registration.
- Important symbols/config: `XMethod`, `XMethodMatcher`, and `XMethodWorker` define the user-extensible interfaces; `SimpleXMethodMatcher` packages regex class/method matching and a callable worker; `register_xmethod_matcher` validates matcher shape, enforces per-locus uniqueness, and prepends to `locus.xmethods`.
- Dependencies/integration/risks: integrates with GDB’s xmethod lookup machinery and with command/xmethod.py for info/toggling; matcher validation is interface-level only, and enabled-method semantics rely on matcher implementations honoring their `methods` table.
