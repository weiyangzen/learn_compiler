## `sources/binutils-gdb/gdb/python/python.c`
- Purpose: core bridge between GDB and embedded Python. It defines the Python extension language descriptor, implements `python` / `python-interactive` CLI commands, exposes the `_gdb` module API, manages interpreter lifecycle, and wires Python into GDB extension hooks such as pretty-printers, frame filters, styling, event hooks, and missing-debuginfo handlers.
- Important symbols/config: `extension_language_python`; `python_extension_script_ops` / `python_extension_ops`; global interpreter state like `gdb_python_initialized`, `py_isinitialized`, `gdb_module`, `gdb_python_module`; RAII entry guard `gdbpy_enter`; error-printing mode `gdbpy_should_print_stack` with `none|full|message`; early-init settings `python_ignore_environment` and `python_dont_write_bytecode`.
- Key implementation points: `eval_python_command` compiles/evals code in `__main__`; `execute_gdb_command` exposes `gdb.execute(...)` with output capture/styling control and careful prompt/stdin restoration; `gdbpy_rbreak`, `gdbpy_decode_line`, `gdbpy_parse_and_eval`, `gdbpy_format_address`, `gdbpy_write`, `gdbpy_warning` are major Python-callable helpers; `gdbpy_post_event` funnels callables onto the main thread; `gdbpy_before_prompt_hook`, `gdbpy_colorize`, and `gdbpy_colorize_disasm` provide Python customization points.
- Dependencies/integration: tightly coupled to GDB command parsing, UI streams, event loop, inferior/program-space state, symbol lookup, breakpoint actions, type printers, and Python C API. `PyImport_AppendInittab` registers `_gdb` and `_gdbevents`; `INIT_GDB_FILE (python)` installs CLI commands and settings.
- Risks: heavy global state and many version-dependent init paths (`<3.9`, `3.9-3.13`, `>=3.14`) increase maintenance risk; correctness depends on GIL/active-language restoration in `gdbpy_enter`; many hooks swallow Python failures by printing and continuing; replay/CLI execution paths manually manage prompt blocking and styling, which is easy to regress.
- Study notes: follow `gdbpy_enter` first, then `gdbpy_initialize`/`do_start_initialization`, then the `python_GdbMethods` table to map Python API surface to implementations. The non-`HAVE_PYTHON` branch is intentionally a placeholder-only CLI shim.

## `sources/binutils-gdb/gdb/python/python.h`
- Purpose: minimal public header for generic GDB-side Python integration.
- Important symbols: exports `extension_language_python`, `python_cmd_element`, and `gdbpy_current_objfile`.
- Integration role: lets non-Python-specific GDB code reference the Python extension language definition, the `python` command element, and the transient “current objfile while autoloading/executing objfile scripts” state.
- Risks: `gdbpy_current_objfile` is explicitly only valid during `gdbpy_source_objfile_script` / `gdbpy_execute_objfile_script`; any broader use would be unsafe.
- Study notes: this header is intentionally narrow; most implementation detail lives in `python.c` and internal Python headers.

## `sources/binutils-gdb/gdb/quick-symbol.h`
- Purpose: abstract interface for “quick” symbol access, allowing symbol readers to answer symbol/file queries without eagerly expanding full debug info.
- Important symbols/config: `block_search_flag_values` (`SEARCH_GLOBAL_BLOCK`, `SEARCH_STATIC_BLOCK`); callback typedefs like `symbol_filename_listener`, `search_symtabs_file_matcher`, `search_symtabs_symbol_matcher`, `search_symtabs_lang_matcher`, `compunit_symtab_iteration_callback`; abstract class `quick_symbol_functions`.
- Key API surface: capability checks (`has_symbols`, `has_unexpanded_symtabs`), source/symbol lookup (`find_last_source_symtab`, `lookup_global_symbol_language`, `find_symbol_by_address`, `find_pc_sect_compunit_symtab`), bulk expansion (`expand_all_symtabs`), filename enumeration (`map_symbol_filenames`), and the flexible `search(...)` entry point that can filter by file, symbol name, language, block scope, and domain before invoking a compunit callback.
- Dependencies/integration: depends on `symtab.h`, `iteration-status.h`, and GDB symbol abstractions like `objfile`, `symtab`, `compunit_symtab`, `lookup_name_info`, `bound_minimal_symbol`.
- Risks: the interface is performance-sensitive and semantically subtle, especially `search(...)` where some filtering is advisory (“may be skipped”); implementors must preserve expansion/laziness guarantees and callback stop behavior.
- Study notes: treat this as a vtable contract for symbol-reader backends; the comments on `search(...)` are the real semantic spec.

## `sources/binutils-gdb/gdb/ravenscar-thread.c`
- Purpose: thread-stratum target for Ada Ravenscar runtimes on bare-metal targets, projecting Ada tasks as GDB threads even when the underlying target only exposes CPU threads.
- Important symbols/config: `ravenscar_thread_target`; runtime symbol names `__gnat_running_thread_table`, `system__tasking__debug__known_tasks`, `system__tasking__debug__first_task`, `system__bb__threads__initialize`; setting `ravenscar_task_support`; per-target CPU mapping `m_cpu_map`.
- Key implementation points: Ravenscar task PTIDs are `(pid,0,tid)` while CPU/base threads are `(pid,lwp,0)`; `get_base_thread_from_ravenscar_task` maps task->CPU thread; `wait`/`resume` proxy events through the base thread while retargeting current task; `update_thread_list` populates task threads from Ada runtime data; register access for suspended tasks reads/writes saved context in memory through `ravenscar_arch_ops`, with special handling for lazy FP state via `get_fpu_state`.
- Dependencies/integration: depends on Ada task helpers (`ada_get_task_info_from_ptid`, `iterate_over_live_ada_tasks`, `ada_get_tcb_types_info`), target stack layering, regcache, minimal symbols, and inferior-created observer hookup in `INIT_GDB_FILE (ravenscar)`.
- Risks: implementation assumes LWP==CPU number for underlying remote threads and specific GNAT runtime symbols/layouts; several operations read inferior memory while in target methods, so reentrancy is carefully but not trivially avoided; FP handling depends on architecture-specific offsets and lazy-FPU conventions.
- Study notes: the central model is “task threads are synthetic, CPU threads are real.” Read `fetch_registers`/`store_registers` together with `ravenscar_arch_ops` in the header.

## `sources/binutils-gdb/gdb/ravenscar-thread.h`
- Purpose: architecture-specific policy object for Ravenscar saved-register layout and lazy-FPU rules.
- Important symbols/config: `ravenscar_arch_ops` constructor parameters define register-offset table, stack-saved register range, lazy-FPU metadata (`v_init_offset`, `fpu_context_offset`, FP register range).
- Key behavior: `on_demand_fp()` and `is_fp_register()` classify special FP handling; `fetch_register`/`store_register` move registers between task context memory and a `regcache`; helpers decide whether a register comes from the thread descriptor or from stack save area.
- Dependencies/integration: consumed by `gdbarch_ravenscar_ops(...)` users in `ravenscar-thread.c`; relies on `gdb::array_view`, `regcache`, `CORE_ADDR`, and GDB register numbering.
- Risks: correctness is entirely offset-driven; bad architecture tables silently corrupt register views. Constructor asserts catch some shape errors, not semantic offset mistakes.
- Study notes: this is a compact ABI contract between per-architecture Ravenscar support and the generic task-thread layer.

## `sources/binutils-gdb/gdb/record-btrace.c`
- Purpose: record/replay target layer for branch tracing (BTS / Intel PT). It enables branch trace collection, presents instruction/call history, and implements replay over recorded control flow.
- Important symbols/config: `record_btrace_target`; global config `record_btrace_conf`; replay memory policy `replay_memory_access` (`read-only` or `read-write`); CPU decode override state `record_btrace_cpu_state` / `record_btrace_cpu`; async handler `record_btrace_async_inferior_event_handler`; command trees under `record btrace`, `set/show record btrace`.
- Key implementation points: `record_btrace_push_target` pushes the target and installs new-thread auto-enable behavior; `record_btrace_target_open` enables tracing per thread; `info_record`, `insn_history*`, and `call_history*` fetch and format trace data; replay state is held per-thread in `tp->btrace.replay`; during replay, register fetch is mostly synthetic and only reliably supplies PC; `resume`/`wait` implement forward/reverse stepping by moving branch-trace iterators rather than the live inferior; custom unwinders (`record_btrace_frame_unwind`, `record_btrace_tailcall_frame_unwind`) reconstruct call history frames from trace functions, not stack memory.
- Dependencies/integration: depends on generic record framework, btrace decode/fetch APIs, thread/inferior infrastructure, async event loop, disassembler/UI, frame unwinding, breakpoint checks, and interpreter notifications (`interps_notify_record_changed`).
- Risks: replay uses live memory, not recorded data, so writes are blocked by policy and most memory reads are restricted; unwinding is intentionally partial/unavailable for non-PC registers; replay state, async notification, and per-thread move flags (`BTHR_*`) are complex and easy to desynchronize; AUX trace entries and gaps require special-case stepping/display.
- Study notes: read in layers: configuration/CLI, target open/close, history printers, replay engine (`record_btrace_start_replaying`, `resume`, `wait`, single-step helpers), then unwinders. The core invariant is that branch trace reconstructs control flow only, not full architectural state.

## `sources/binutils-gdb/gdb/record-btrace.h`
- Purpose: narrow public header for branch-trace target integration.
- Important symbols: exports `record_btrace_push_target()` and `record_btrace_get_cpu()`.
- Integration role: lets other GDB components push the btrace record target and query the currently configured decode CPU override from `set record btrace cpu`.
- Risks: API is intentionally tiny; callers must understand that `record_btrace_get_cpu()` may return `NULL` to mean “auto”.
- Study notes: almost all behavior is private to `record-btrace.c`; this header is just the cross-module entry point.
