## `sources/binutils-gdb/gdb/infrun.h`
- Purpose: central run-control interface for GDB inferior execution; declares execution state flags, stop/resume APIs, signal policy hooks, UI notification hooks, and commit-resume RAII helpers.
- Important symbols/configuration: `debug_infrun` plus `infrun_debug_printf`/scoped debug macros; user-facing globals like `stop_on_solib_events`, `sched_multi`, `step_stop_if_no_debug`, `non_stop`, `disable_randomization`; execution state via `execution_direction`, `get_stop_id()`, cached `target_wait` status helpers, and `global_thread_step_over_list`.
- Dependencies: ties together thread/process abstractions (`thread_info`, `process_stratum_target`), frames/symtabs (`frame_info_ptr`, `symtab_and_line`), signals, wait statuses, breakpoint stepping, UI/output, and observer/interpreter notifications.
- Integration role: this header is the public seam between infrun implementation and the rest of GDB; callers clear and set proceed state, compute user-visible resume sets, stop/restart inferiors, update signal handling, and notify UIs/interpreters after real stops.
- Risks: large mutable global surface means subtle state coupling; cached last-wait status and “user visible vs actual resumed threads” distinction can cause correctness issues if callers mix internal stepping-off behavior with frontend-visible state.
- Study notes: `scoped_disable_commit_resumed`/`scoped_enable_commit_resumed` are key to understanding deferred resume commit semantics across stacked targets; comments document an important nesting contract and exception-safety constraint.

## `sources/binutils-gdb/gdb/inline-frame.c`
- Purpose: implements synthetic inline-frame unwinding and per-thread hidden-inline-frame state so GDB can present/step through inlined functions as stack frames.
- Important symbols/configuration: `inline_state` caches `thread`, `skipped_frames`, `saved_pc`, and `function_symbols`; `inline_states` is the global per-thread store; `inline_frame_unwind` is the legacy unwinder; `skip_inline_frames`, `step_into_inline_frame`, `inline_skipped_symbol`, and `frame_inlined_callees` are the main behavior entry points.
- Dependencies: uses blocks/symbol tables (`block_for_pc`, `blockvector_for_pc`, `symbol`), frame machinery (`get_prev_frame_always`, `get_next_frame`, `frame_id`), breakpoint stop chains (`bpstat`, `breakpoint`), register cache for PC validity, and CLI maintenance command registration.
- Integration role: inserts a pseudo-unwinder that fabricates `INLINE_FRAME`s when debug info shows inline scopes; stop handling can cache skipped inline frames, and frame/step logic consults this cache to expose hidden inline callees progressively.
- Risks: state validity depends on current PC matching `saved_pc`; any stale `thread_info *` or missed cache clearing on resume/thread lifecycle would corrupt behavior. The unwinder deliberately avoids `frame_unwind_got_register` to break an ID/unwind dependency cycle; copying this pattern elsewhere would be unsafe.
- Study notes: `gather_inline_frames` and `block_starting_point_at` are the core DWARF/block-structure heuristics; `maintenance info inline-frames` is a useful diagnostic path for understanding cached vs recomputed inline state.

## `sources/binutils-gdb/gdb/inline-frame.h`
- Purpose: public declarations for inline-frame support and the synthetic inline unwinder.
- Important symbols/configuration: `inline_frame_unwind`; state-management APIs `skip_inline_frames`, both `clear_inline_frame_state` overloads, `step_into_inline_frame`, `inline_skipped_frames`, `inline_skipped_symbol`, `frame_inlined_callees`.
- Dependencies: exposes `thread_info`, `process_stratum_target`, `bpstat`, `frame_info_ptr`, and `symbol`-based APIs without defining the implementation details.
- Integration role: lets stop/resume code clear cached hidden-inline state, and lets stack/step code query or reveal hidden inline callees.
- Risks: contract is stateful and thread-specific; callers must clear hidden state when threads/processes are resumed or replaced, or UI/step semantics become stale.
- Study notes: comments explain the user-visible policy: user breakpoints on a specific inline function suppress skipping so the stop appears “in” that inline frame.

## `sources/binutils-gdb/gdb/interps.c`
- Purpose: runtime manager for GDB interpreters (CLI, MI, TUI, etc.), including factory registration, current/top-level selection, command dispatch, and cross-UI event fanout.
- Important symbols/configuration: `interp_factory_register`, `interp_lookup`, `set_top_level_interpreter`, `interp_exec`, `interpreter_exec_cmd`; persistent registries `interpreter_factories` and per-UI `interp_list`; `interps_notify_*` template-based notification wrappers.
- Dependencies: depends on `ui`, `ui_out`, event loop integration, command registration/completion, scoped restore utilities, and the `interp` base class defined in `interps.h`.
- Integration role: this is the switching layer between user interfaces and core debugger events. It ensures the top-level interpreter receives lifecycle notifications even when commands are executed through another interpreter.
- Risks: interpreter switching flushes output, suspends/resumes hooks, and mutates globals like `current_uiout` and `interpreter_p`; reentrancy or partial initialization bugs would be visible across all UIs. `-interpreter-exec` semantics are subtle because `command_interpreter` can differ from `current_interpreter`.
- Study notes: `interps_notify` plus `SWITCH_THRU_ALL_UIS()` is the broadcast path to trace when target/thread/inferior events surface in MI/CLI.

## `sources/binutils-gdb/gdb/interps.h`
- Purpose: declares the interpreter abstraction and public interpreter-management APIs.
- Important symbols/configuration: abstract class `interp` with lifecycle (`init`, `resume`, `suspend`), execution (`exec`), output (`interp_ui_out`, `get_stdout`/`stderr`/`stdlog`/`stdtarg`), event-loop hook (`do_one_event`), capability flags (`supports_command_editing`, `supports_new_ui`), and many notification virtuals (`on_normal_stop`, `on_target_resumed`, `on_breakpoint_*`, etc.).
- Dependencies: uses intrusive lists for per-UI interpreter ownership, event-loop APIs, UI file abstractions, symbols/breakpoints/inferiors/solibs/trace state variables, and `user_selected_what`.
- Integration role: provides the base contract each interpreter implementation must satisfy and the notification surface used by core subsystems to report debugger state changes.
- Risks: many notification methods default to no-op, so missing overrides can silently drop user-visible behavior. `scoped_restore_interp` assumes a valid previous interpreter and restores by name lookup, so lifecycle ordering matters.
- Study notes: output ownership is interpreter-centric, then forwarded to UI channels; this explains why switching interpreters also swaps `current_uiout` and may affect paging/logging behavior.

## `sources/binutils-gdb/gdb/iq2000-tdep.c`
- Purpose: IQ2000 architecture backend for GDB: register definitions, pointer/address conversion, prologue analysis, unwinding, breakpoint encoding, ABI return/call conventions, and `gdbarch` registration.
- Important symbols/configuration: register enum (`E_R*`, `E_PC_REGNUM`, `E_SP_REGNUM`, `E_FP_REGNUM`, `E_FN_RETURN_REGNUM`); Harvard address helpers `insn_ptr_from_addr`/`insn_addr_from_ptr`; prologue scanner macros for `ADDIU`, `MOVE`, `STORE WORD`; `iq2000_frame_cache`; return handling via `iq2000_return_value`; call setup via `iq2000_push_dummy_call`.
- Dependencies: built on generic GDB arch/frame infrastructure (`gdbarch`, frame base/unwind APIs, DWARF2 unwinders, regcache, memory access, symtab/line lookup, BFD arch info).
- Integration role: plugs IQ2000-specific semantics into `gdbarch_init`: register set, scalar sizes/formats, prologue skipping, stack frame layout, software breakpoint bytes, dummy calls, and unwinders.
- Risks: prologue analysis is instruction-pattern based and legacy-tolerant; optimized or unusual compiler output can confuse saved-register/frame-size reconstruction. Return-value and argument passing logic encode ABI assumptions that would break if toolchains differ from this model.
- Study notes: `iq2000_scan_prologue` is the critical ABI-recovery routine; `iq2000_pass_8bytetype_by_address` and `iq2000_push_dummy_call` capture most of the calling convention nuance.

## `sources/binutils-gdb/gdb/jit-reader.in`
- Purpose: C ABI template header for external JIT readers/unwinders loaded by GDB; defines the plugin contract for debug-info ingestion and frame unwinding.
- Important symbols/configuration: `GDB_READER_INTERFACE_VERSION`; `GDB_DECLARE_GPL_COMPATIBLE_READER`; placeholder typedef `GDB_CORE_ADDR` via `@TARGET_PTR@`; symbol-building callbacks (`gdb_object_open`, `gdb_symtab_open`, `gdb_block_open`, `gdb_symtab_add_line_mapping`, `gdb_object_close`); unwind callbacks (`gdb_unwind_reg_get`, `gdb_unwind_reg_set`, `gdb_get_frame_id`); entry point `gdb_init_reader`.
- Dependencies: pure ABI surface meant for shared objects, with opaque `gdb_object`, `gdb_symtab`, `gdb_block`, `gdb_reader_funcs`, and callback structs carrying `priv_data`.
- Integration role: external readers parse target-resident JIT metadata into GDB symbol tables and optionally provide custom unwinding/frame-ID logic for JIT frames.
- Risks: strict ownership rules around `gdb_reg_value.free`, non-optional function pointers in `gdb_reader_funcs`, and version/license checks mean ABI mismatches will fail hard. Since addresses and register numbers are target/DWARF-facing, reader bugs can corrupt symbol or unwind state.
- Study notes: comments define the memory-management contract very explicitly; this file is the authoritative plugin ABI, not just declarations.

## `sources/binutils-gdb/gdb/jit.c`
- Purpose: implements GDB’s JIT interface support: discovery of JIT descriptors/breakpoints, loading JIT-produced symbols via plugin or BFD, lifecycle cleanup, and optional JIT-frame unwinding through a loaded reader.
- Important symbols/configuration: `jit_reader_dir`, `jit_break_name`, `jit_descriptor_name`, `jit_debug`; loader path `jit_reader_load`/`jit_reader_unload`; reader wrapper `jit_reader`; symbol-construction proxies `gdb_object`, `gdb_symtab`, `gdb_block`; unwind proxy `jit_frame_unwind`; observer hooks `jit_inferior_created_hook`, `jit_inferior_execd_hook`, `jit_inferior_exit_hook`; commands `maintenance info jit`, `jit-reader-load`, `jit-reader-unload`.
- Dependencies: touches many core subsystems: dynamic loading (`gdb_dlopen`), inferior memory reads, objfiles/symtabs/blockvectors, breakpoints, observers, BFD symbol loading fallback, frame unwinding, regcache snapshots, CLI/UI output, and current program space iteration.
- Integration role: when a JIT producer exposes `__jit_debug_register_code` and `__jit_debug_descriptor`, this module plants event breakpoints, reads `jit_descriptor`/`jit_code_entry` chains, materializes objfiles for generated code, and prepends a JIT unwinder per architecture.
- Risks: mixed plugin/BFD fallback path is complex; stale loaded reader state or inferior exit without unregistering code requires explicit cleanup. The pseudo-unwinder caches rewritten register state in a detached regcache, so reader mistakes can yield misleading stack traces rather than obvious failures.
- Study notes: `finalize_symtab` is the bridge from plugin callback data structures to real GDB blockvectors/symtabs; `jit_frame_sniffer` does more than sniffing by performing unwind work eagerly and caching results.

## `sources/binutils-gdb/gdb/jit.h`
- Purpose: shared declarations for GDB’s JIT support, including inferior-visible protocol structures and objfile-attached metadata.
- Important symbols/configuration: protocol enum `jit_actions_t` with fixed values (`JIT_NOACTION`, `JIT_REGISTER`, `JIT_UNREGISTER`); transport structs `jit_code_entry` and `jit_descriptor`; objfile metadata structs `jiter_objfile_data` and `jited_objfile_data`; exported hooks `jit_breakpoint_re_set` and `jit_event_handler`.
- Dependencies: relies on `CORE_ADDR`, `ULONGEST`, `objfile`, `inferior`, `minimal_symbol`, and `breakpoint`.
- Integration role: `jit_descriptor`/`jit_code_entry` mirror the in-inferior protocol, while `jiter_objfile_data` and `jited_objfile_data` let normal objfiles and generated objfiles carry JIT bookkeeping inside GDB.
- Risks: comments explicitly state enum values are protocol-stable and cannot change. Metadata fields like `cached_code_address` and breakpoint ownership are critical for relocation-aware reinstallation and deletion cleanup.
- Study notes: this header separates “JIT producer” metadata from “JIT-generated objfile” metadata, which is useful when tracing lifetime and ownership.

## `sources/binutils-gdb/gdb/language.c`
- Purpose: core language-selection and language-policy manager for GDB: current language tracking, auto/manual switching, range/case settings, primitive/default language behaviors, and command registration.
- Important symbols/configuration: global state `global_current_language`, `expected_language`, `language_mode`, `range_mode`, `case_mode`, `range_check`, `case_sensitivity`, `warn_frame_lang_mismatch`; lazy switching via `lazy_language_setter`; RAII helper `scoped_restore_current_language`; registry `language_defn::languages`; default unknown-language instance `unknown_language_defn`.
- Dependencies: uses frames/symbols/types/values, parser and C-language helpers, varobj, demangling, command registration, filename-language mapping, and per-architecture registry storage via `registry<gdbarch>`.
- Integration role: mediates user-visible `set/show language`, `set/show check range`, `set/show case-sensitive`, frame-language mismatch warnings, and per-architecture language type metadata (`language_gdbarch`, primitive types, string/bool type selection).
- Risks: global mutable language state affects parsing/printing behavior across GDB. Auto mode relies on selected frame language and lazy callbacks, so ordering and exception handling matter. Many default behaviors fall back to C semantics, which is practical but easy to overlook when adding a new language.
- Study notes: the file has two layers: command/state management near the top, and reusable default `language_defn` implementations plus per-arch type metadata near the bottom. `unknown_language` is intentionally error-heavy to surface unsupported operations.

## `sources/binutils-gdb/gdb/language.h`
- Purpose: primary interface for GDB source-language support, including language modes/settings, per-arch language metadata, pass-by-reference policy, and the `language_defn` virtual interface.
- Important symbols/configuration: enums `range_check`, `array_ordering`, `case_sensitivity`, `macro_expansion`, `language_mode`; `language_arch_info` with bool/string-char and primitive-type support; `language_pass_by_ref_info`; base class `language_defn` with extensive overridable hooks for parsing, printing, symbol lookup/matching, trampolines, arrays/strings, demangling, watch expressions, and macro expansion; RAII helpers `scoped_restore_current_language` and `scoped_switch_to_sym_language_if_auto`.
- Dependencies: exposed across symbol, expression, value/type printing, completion, blocks, frames, and gdbarch-specific type systems.
- Integration role: every language frontend plugs into this contract, while the rest of GDB queries `current_language` or helper wrappers (`language_bool_type`, `language_lookup_primitive_type`, `skip_language_trampoline`, `language_pass_by_reference`) instead of hardcoding language-specific logic.
- Risks: the interface is broad and many defaults are C-oriented; new languages that forget to override matching, array semantics, symbol storage form, or printing hooks may behave plausibly but incorrectly. The `current_language` macro hides lazy initialization behavior, which matters for reentrancy.
- Study notes: `language_arch_info` is the per-OS/ABI escape hatch for builtin/primitive types that may not come from program symbols; `store_sym_names_in_linkage_form_p` is especially important for understanding symbol table storage and lookup strategy.
