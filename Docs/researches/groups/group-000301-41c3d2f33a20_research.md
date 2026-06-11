## `sources/binutils-gdb/gdb/event-top.c`
Purpose: top-level CLI/event-loop glue for GDB. It connects readline or non-readline stdin handling, prompt display, command assembly/execution, async signal delivery, quit handling, and interruptible `select` behavior.

Important symbols/configuration: `set_editing_cmd_var`, `exec_done_display_p`, `call_stdin_event_handler_again_p`, `bt_on_fatal_signal`, `after_char_processing_hook`, async signal tokens (`sigint_token`, `async_sigterm_token`, etc.), `callback_handler_installed`, and `sync_quit_force_run`. The readline path is wrapped by `gdb_rl_callback_read_char_wrapper_*` and `gdb_rl_callback_handler` to catch GDB exceptions safely across non-EH-aware readline code via SJLJ. Prompt/state flow is driven by `display_gdb_prompt`, `top_level_prompt`, `async_disable_stdin`, `async_enable_stdin`, and `command_line_handler`.

Dependencies/integration: heavily depends on `ui`, `top`, `interps`, `observable`, `terminal`, `inferior`, `target`, `async-event`, `ser-event`, and readline. It notifies `before_prompt` observers, which lets extension languages alter prompts, and relies on the extension-layer quit flag APIs through `set_quit_flag`/`check_quit_flag`. `interruptible_select` integrates the quit serial event so SIGINT-like wakeups can interrupt blocking waits without races.

Risks: this file mixes signal handlers, longjmp/SJLJ exception paths, readline internals, thread-local SIGSEGV dispatch, and UI state machines; regressions here can corrupt prompts, lose input, or deadlock/ignore interrupts. There is explicit version-sensitive readline handling (`RL_VERSION_MAJOR >= 7`) and sanitizer-specific behavior in `interruptible_select`, so portability bugs are a real concern.

Study notes: follow the control path `gdb_setup_readline` -> `ui->call_readline` -> `command_line_handler` -> `handle_line_of_input` -> `command_handler`. Separately trace signal flow `handle_sigint`/`handle_sigterm` -> async token -> `async_request_quit`/`async_sigterm_handler`, and note how prompt state (`PROMPT_*`) gates stdin registration and prompt rendering.

## `sources/binutils-gdb/gdb/event-top.h`
Purpose: public declarations for the event-top layer: quit handling, signal setup, readline wiring, prompt display, and a few global knobs used elsewhere in GDB.

Important symbols/configuration: `quit_handler_ftype`, global `quit_handler`, `sync_quit_force_run`, `QUIT` macro expanding to `maybe_quit()`, `catch_exceptions` template for converting thrown `gdb_exception`s back into quit flags, and `scoped_segv_handler_restore` for per-thread SIGSEGV handler override. It also exports readline wrapper entry points and state variables such as `set_editing_cmd_var` and `after_char_processing_hook`.

Dependencies/integration: includes `extension.h`, so quit-flag propagation is coupled to extension-language cooperative SIGINT support. This header is the narrow interface used by code that needs prompt/quit behavior without depending on all of `event-top.c`.

Risks: `catch_exceptions` silently converts quit exceptions into flags and returns a fallback value, so callers must be deliberate about when swallowing control-flow exceptions is acceptable. `QUIT` is macro-based and side-effectful.

Study notes: treat this header as the contract for top-level responsiveness. The most important concepts are “quit as deferred exception” and “prompt/readline control is centralized here.”

## `sources/binutils-gdb/gdb/exceptions.c`
Purpose: rendering layer for `gdb_exception` objects. It flushes pending output, restores terminal state if needed, strips styling when the destination cannot emit escapes, and prints annotated error/quit messages.

Important symbols/configuration: `print_flush`, `print_exception`, `exception_print`, and `exception_fprintf`. `print_exception` distinguishes `RETURN_QUIT`/`RETURN_FORCED_QUIT` from `RETURN_ERROR` and emits annotations accordingly.

Dependencies/integration: depends on terminal ownership (`target_terminal`), serial draining, UI streams, annotations, and CLI styling wrappers. It is the user-visible endpoint for exceptions caught in higher layers like command execution or extension handling.

Risks: it assumes exception messages are valid and line-oriented; formatting/annotation behavior is tightly coupled to MI/CLI expectations. Any change to flush timing can reorder output around errors.

Study notes: the split is “flush first, then print prefix, then message, then annotation.” This preserves diagnostics ordering across buffered stdio and serial-backed streams.

## `sources/binutils-gdb/gdb/exceptions.h`
Purpose: minimal public API for printing `gdb_exception` instances.

Important symbols/configuration: `exception_print` and `exception_fprintf`, both operating on `ui_file` and `gdb_exception`.

Dependencies/integration: intentionally tiny; users of the exception printing layer do not need the implementation details from `exceptions.c`.

Risks: none in the header itself beyond the API’s reliance on the semantics of `gdb_exception.reason` and `message`.

Study notes: this file exists purely to keep exception formatting centralized instead of duplicating ad hoc printing logic.

## `sources/binutils-gdb/gdb/exec.c`
Purpose: executable-file target support. It opens/attaches exec files, manages executable BFD state in program spaces, exposes file-backed memory as a target, validates attach-time exec mismatches, and implements user commands like `file`, `exec-file`, and `section`.

Important symbols/configuration: `exec_target` (`target_ops` implementation), `write_files`, `exec_file_mismatch_mode` (`ask`/`warn`/`off`), `exec_file_attach`, `try_open_exec_file`, `validate_exec_file`, `build_section_table`, `section_table_xfer_memory_partial`, and `print_section_info`. `INIT_GDB_FILE(exec)` registers CLI commands and settings.

Dependencies/integration: depends on `program_space`, `inferior`, BFD/gdb_bfd, symbol loading (`symbol_file_add_main`), build-id checks, and target stack manipulation. `program_space::add_target_sections` pushes `exec_ops` into inferiors that share the space, making executable sections available through the target memory API.

Risks: file opening logic branches across local vs target filesystems, read-only vs read-write, `.exe` fallback, path canonicalization, and build-id mismatch recovery; this is easy to break on platform edges. Memory transfer helpers assume section metadata is accurate; wrong section relocation or address adjustment can yield misleading reads. The `file_command` comment notes missing rollback if symbol loading fails after exec-file changes.

Study notes: trace three clusters separately: command-level file selection (`file_command`/`exec_file_command`), program-space section ownership (`add_target_sections`/`remove_target_sections`), and file-backed memory reads (`exec_target::xfer_partial`, `section_table_*`). The attach validation path is especially useful for understanding how GDB reconciles target-discovered executables with current local symbols.

## `sources/binutils-gdb/gdb/exec.h`
Purpose: public interface for exec-file handling and file-backed memory transfer helpers.

Important symbols/configuration: declarations for `build_section_table`, `exec_on_vfork`, `exec_read_partial_read_only`, `section_table_xfer_memory_partial`, `section_table_read_available_memory`, `exec_set_section_address`, `print_section_info`, `try_open_exec_file`, and `no_executable_specified_error`.

Dependencies/integration: bridges target memory logic, program-space section management, and symbol-file loading code. The defaulted `match_cb` on `section_table_xfer_memory_partial` shows this helper is meant to be reused by other target-memory code paths.

Risks: callers must respect the contract that exactly one of `readbuf` or `writebuf` is non-null, and that returned statuses are target transfer statuses rather than raw byte counts.

Study notes: this header gives a good map of the exec subsystem’s externally relevant pieces: attach/open, memory exposure, section relocation, and diagnostics.

## `sources/binutils-gdb/gdb/expanded-symbol.c`
Purpose: `quick_symbol_functions` implementation for objfiles whose symbols are already fully expanded, avoiding any lazy symtab expansion machinery.

Important symbols/configuration: `expanded_symbols_functions::find_last_source_symtab`, `lookup_global_symbol_language`, `search`, and `find_symbol_by_address`. `search` intentionally skips prefiltering by `lookup_name`/`symbol_matcher` and simply passes matching compunits to the callback because all symtabs are already expanded.

Dependencies/integration: relies on `compunit_symtab`, `symtab`, `source` helpers like `symtab_to_fullname`, and the `quick-symbol` interface defined elsewhere. The file is targeted at eager symbol producers, explicitly mentioning JIT reader use.

Risks: `lookup_global_symbol_language` is a stub that always returns `language_unknown` and reports no symbol found; callers relying on language deduction will get nothing here. `search` may do more work than lazy implementations because it delegates symbol filtering to callbacks after compunit selection.

Study notes: the key design choice is “do not build secondary indexes; just iterate the existing expanded CU list.” This is simple but shifts selectivity and performance tradeoffs to callers.

## `sources/binutils-gdb/gdb/expanded-symbol.h`
Purpose: class definition for the eager/expanded implementation of `quick_symbol_functions`.

Important symbols/configuration: `expanded_symbols_functions` stores `std::vector<compunit_symtab *> m_compunit_symtabs`; reports `has_symbols=true`, `has_unexpanded_symtabs=false`; makes `expand_all_symtabs`, `dump`, `print_stats`, and `map_symbol_filenames` no-ops; and returns `nullptr` from `find_pc_sect_compunit_symtab` with a comment that the caller already iterates existing CUs.

Dependencies/integration: plugs into the `quick_symbol_functions` polymorphic API. The constructor takes ownership only of the vector container, not the CU objects themselves.

Risks: many methods are intentionally skeletal, so this implementation is only safe where callers tolerate limited quick-symbol capabilities. Lifetime of raw `compunit_symtab *` entries must outlive the object.

Study notes: compare this against lazy quick-symbol backends when studying GDB symbol loading; it is the minimal “already have everything in memory” adapter.

## `sources/binutils-gdb/gdb/expop.h`
Purpose: core expression-operation model for GDB’s parsed AST. It defines dozens of concrete `expr::operation` subclasses, generic tuple-based helpers, objfile-reference tracking, constant-folding predicates, dumping hooks, and agent-expression generation entry points.

Important symbols/configuration: `expr::operation` base class and helpers `tuple_holding_operation` and `maybe_constant_operation`; `check_objfile` overload set; `check_constant` overload set; `convert_reference_to_target_type`; and many concrete operations like `var_value_operation`, `add_operation`, `structop_*`, `assign_operation`, `funcall_operation`, `type_operation`, `decltype_operation`, and `cxx_cast_operation`. Many operations override `do_generate_ax` to lower into agent expressions via `gen_expr_binop`/`gen_expr_unop`/`gen_expr_structop`.

Dependencies/integration: tightly coupled to `expression.h`, type/value APIs, symbol/block/minsym representations, C/C++ ABI helpers, and agent-expression support. `expprint.c` supplies several `dump_for_expression` overload implementations used here.

Risks: this header embeds substantial behavior inline, so ABI/compile-cost sensitivity is high. Correctness depends on subtle evaluation-mode distinctions (`EVAL_NORMAL` vs `EVAL_AVOID_SIDE_EFFECTS`), lvalue/reference handling, and opcode-specific coercions. The many templated operation families make debugging dispatch errors harder.

Study notes: study in layers. First learn the generic scaffolding (`operation`, tuple storage, constant/objfile checks). Then examine representative concrete ops: variable lookup, arithmetic, dereference/address-of, struct/member access, casts, and function call. The repeated pattern is “evaluate operands, normalize reference/lvalue concerns, then delegate to `eval_op_*` helpers.”

## `sources/binutils-gdb/gdb/expprint.c`
Purpose: debug-print support for expression trees. It dumps operations and associated payloads in a readable tree form for developer diagnostics.

Important symbols/configuration: `debug_exp`, namespace `expr` overloads for `dump_for_expression`, and `float_const_operation::dump`. Opcode names are emitted through `std-operator.def`, preserving a single operator-name source.

Dependencies/integration: implements the dump hooks declared in `expop.h` and relies on symbol/type/value formatting helpers, including `type_print`, `core_addr_to_string`, `print_floating`, and `internalvar_name`. `expression::dump` in `expression.h` routes through these methods.

Risks: intended for debugging, not stable user-facing output. If new operation payload types are added without matching `dump_for_expression` overloads, dumps may become incomplete or fail to compile.

Study notes: this file is useful for understanding the AST shape defined in `expop.h`; it reveals how each node stores symbols, types, strings, flags, and child operations.

## `sources/binutils-gdb/gdb/expression.h`
Purpose: main expression AST interface and parser/evaluator API. It defines opcodes, evaluation modes, the `expr::operation` base class, the `expression` object wrapper, innermost-block tracking, parser flags, and completion hooks.

Important symbols/configuration: `enum exp_opcode` via `std-operator.def`, `enum noside`, `expr::operation`, `expression` with `language_defn`, `gdbarch`, and `op`, `innermost_block_tracker`, `parser_flag`, and parser entry points like `parse_expression`, `parse_expression_for_completion`, and `parse_exp_1`. `evaluate_subexp_do_call` is the shared function-call evaluator used by operation objects.

Dependencies/integration: this is the hub between parsers, AST operations from `expop.h`, evaluation logic in other translation units, and completion machinery. It also exposes `expression::uses_objfile`, which matters for invalidation when objfiles unload.

Risks: the `noside` contract explicitly admits it still reads target memory in many cases, so users of `EVAL_AVOID_SIDE_EFFECTS` must not assume a pure type-only pass. `exp_opcode` is `uint8_t`, so opcode growth is intentionally bounded.

Study notes: learn the separation of concerns: parsers build `expression.op`, operation subclasses implement semantics, and `expression` mainly carries language/architecture context. `innermost_block_tracker` is important for name resolution and completion context.

## `sources/binutils-gdb/gdb/extension-priv.h`
Purpose: private implementation details for GDB’s extension-language subsystem. It describes extension-language descriptors, script-loading hooks, runtime ops tables, and the state objects used for active-language and signal-handler transitions.

Important symbols/configuration: `extension_language_defn`, `extension_language_script_ops`, `extension_language_ops`, `signal_handler`, `active_ext_lang_state`, `set_active_ext_lang`, and `restore_active_ext_lang`. `extension_language_ops` is the main capability matrix: init/shutdown, embedded-script eval, pretty printers, frame filters, breakpoint conditions, cooperative SIGINT hooks, prompt hooks, colorizers, custom disassembly, and missing-debuginfo/file recovery.

Dependencies/integration: this header is consumed by `extension.c` and by specific language backends. It references CLI script control types, breakpoints, values/types, disassembly, btrace, and program spaces, showing that extension languages can reach many major GDB subsystems.

Risks: the ops table is large and mostly optional; partial implementations must follow documented all-or-nothing groups like type printers or cooperative SIGINT support. Signal-handler state here is critical because extension-language calls can temporarily replace SIGINT behavior.

Study notes: read this file as the capability contract for Python/Guile integration. The most important runtime concept is cooperative SIGINT handling via `set_quit_flag`/`check_quit_flag`.

## `sources/binutils-gdb/gdb/extension.c`
Purpose: central dispatcher and policy layer for extension languages. It identifies script languages, initializes/shuts down backends, auto-loads per-objfile scripts, multiplexes pretty-printers/frame filters/xmethods/colorizers, and coordinates cooperative SIGINT behavior between GDB and active extension languages.

Important symbols/configuration: `extension_language_gdb`, ordered `extension_languages` array (Python before Guile), `get_ext_lang_defn`, `get_ext_lang_of_file`, `ext_lang_initialization`, `eval_ext_lang_from_control_command`, `auto_load_ext_lang_scripts_for_objfile`, `apply_ext_lang_*` wrappers, `active_ext_lang`, `quit_flag`, `cooperative_sigint_handling_disabled`, `set_active_ext_lang`, `restore_active_ext_lang`, `set_quit_flag`, and `check_quit_flag`. The “first one wins” ordering policy is explicit for features shared across multiple languages.

Dependencies/integration: integrates with prompt observers from `event-top.c`, SIGINT installation from `event-top.h`, auto-load, breakpoints, frame printing, objfile preservation, and optional Python/Guile support. `quit_serial_event_set/clear` couples extension SIGINT state to event-loop wakeups.

Risks: concurrency/signal logic is the sharpest area. The MinGW path adds mutex-based protection because interrupt requests can come from separate threads; Unix-like hosts rely on main-thread signal assumptions instead. Changing active-language transitions incorrectly can lose or duplicate pending SIGINTs across GDB and language runtimes.

Study notes: separate this file into two mental models: feature multiplexing across languages, and cooperative SIGINT state transfer. The latter explains why `event-top` includes `extension.h` and why quit handling is not purely local to the CLI.

## `sources/binutils-gdb/gdb/extension.h`
Purpose: public extension-language API. It defines extension language enums, frame-filter and breakpoint-stop enums, type-printer/xmethod abstractions, missing-file result objects, and the exported wrappers that higher-level GDB code calls.

Important symbols/configuration: `extension_language`, `ext_lang_bt_status`, `frame_filter_flags`, `ext_lang_frame_args`, `ext_lang_bp_stop`, `ext_lang_type_printers`, `ext_lang_rc`, `xmethod_worker`, `ext_lang_missing_file_result`, and the exported functions for sourcing scripts, auto-loading, pretty printing, frame filtering, xmethods, colorization, custom disassembly, missing-file lookup, and cooperative SIGINT (`check_quit_flag`, `set_quit_flag`). `scoped_disable_cooperative_sigint_handling` is the public RAII control for temporarily forcing SIGINTs into GDB’s global path.

Dependencies/integration: this is the interface consumed both by extension backends and by core subsystems like prompt handling, pretty printing, stack printing, breakpoint evaluation, and missing-debuginfo recovery.

Risks: much of the API returns tri-state status (`OK`/`NOP`/`ERROR`), so callers must preserve the “stop on first success or error” policy implemented in `extension.c`. `ext_lang_missing_file_result` encodes mutually relevant but independent outputs (`filename` and `try_again`), so misuse could lead to ambiguous recovery logic.

Study notes: start here to understand what the extension system promises; then read `extension-priv.h` for backend-facing details and `extension.c` for the actual dispatch policy.

## `sources/binutils-gdb/gdb/extract-store-integer.c`
Purpose: low-level integer/pointer byte conversion utilities for target data, with self-tests. It extracts signed/unsigned integers from target-endian byte arrays, stores integers back into byte arrays, converts typed pointers via `gdbarch`, and copies integers across size changes with truncation/extension.

Important symbols/configuration: templated `extract_integer<T>`, explicit instantiations for `LONGEST` and `ULONGEST`, `extract_typed_address`, templated `store_integer`, `store_typed_address`, and `copy_integer_to_size`. Self-tests cover `copy_integer_to_size` and representation validation in `extract_integer`.

Dependencies/integration: depends on `gdbarch` for pointer representation, `gdbtypes`, array views, and the selftest framework. This code is ABI-relevant because it embodies endianness, sign-extension, and pointer marshalling rules used across debugger-target boundaries.

Risks: integer width/representation checks are strict; oversized buffers are only accepted when all truncated high bytes are consistent sign/zero extension. The little-endian oversized-buffer loop uses reverse indexing and deserves care in future edits. Any bug here will silently corrupt value decoding or memory writes.

Study notes: the core distinction is between generic integer byte packing/unpacking and architecture-defined pointer conversion. The self-tests are valuable because they document intended behavior for truncation and sign extension across endian modes.
