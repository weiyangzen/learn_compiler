## `sources/binutils-gdb/gdb/arm-tdep.h`
- Purpose: central ARM target-dependent interface and shared state for GDB ARM backends. It defines ABI/FP model enums, the `arm_gdbarch_tdep` payload stored in `gdbarch`, displaced-stepping state, and exported ARM helpers used by OSABI-specific files.
- Important symbols: `arm_float_model`, `arm_abi_kind`, `struct_return`, `arm_gdbarch_tdep`, `arm_displaced_step_copy_insn_closure`, `pc_write_style`, and entry points like `arm_process_displaced_insn`, `arm_software_single_step`, `arm_skip_stub`, `arm_read_description`, `arm_read_mprofile_description`.
- Configuration/state: `arm_gdbarch_tdep` carries register-layout capabilities and pseudo-register ranges for FPA/WMMX/VFP/NEON/MVE/PACBTI, M-profile stack pointer register numbers, breakpoint encodings and sizes, jump-buffer layout, ABI return convention, and optional syscall recording hook.
- Dependencies: pulls in `gdbarch.h`, `arch/arm.h`, `infrun.h`, and relies on GDB core types like `regcache`, `frame_info_ptr`, `target_desc`, `type`, and displaced stepping base classes.
- Integration role: this header is the contract between generic ARM support and OS/ABI-specific setup code such as WinCE/BSD variants; `arm-wince-tdep.c` mutates the `arm_gdbarch_tdep` fields defined here.
- Risks/study notes: many fields are capability toggles plus base/count pairs, so consistency matters when pseudo-register sets are synthesized. The displaced-stepping closure is union-heavy and instruction-form-specific, so callers must initialize only the matching branch. Comments note enum/string table coupling (`fp_model_strings` in `arm-tdep.c`), so enum edits have external synchronization requirements.

## `sources/binutils-gdb/gdb/arm-wince-tdep.c`
- Purpose: Windows CE on ARM OSABI glue. It specializes generic ARM behavior for WinCE breakpoints, trampoline skipping, `main` prologue skipping, longjmp layout, and single-stepping.
- Important symbols: `arm_wince_le_breakpoint`, `arm_wince_thumb_le_breakpoint`, `ARM_WINCE_JB_ELEMENT_SIZE`, `ARM_WINCE_JB_PC`, `arm_pe_skip_trampoline_code`, `arm_wince_skip_main_prologue`, `arm_wince_init_abi`, `arm_wince_osabi_sniffer`.
- Dependencies: uses generic ARM hooks from `arm-tdep.h`, Windows ABI init from `windows-tdep.h`, symbol lookup/minsym APIs, memory readers, and gdbarch setter functions.
- Integration role: `arm_wince_init_abi` fills `arm_gdbarch_tdep` fields from `arm-tdep.h` and registers callbacks via `set_gdbarch_*`; `INIT_GDB_FILE` connects the sniffer and ABI init to the architecture registry.
- Risks: trampoline recognition is exact instruction-pattern matching (`ldr ip,[pc]` then `ldr pc,[ip]`), so compiler/linker variations will bypass it. `arm_wince_skip_main_prologue` also assumes a specific `bl __gccmain` pattern and symbol name. Breakpoint bytes are explicitly little-endian and unsuitable for other endian variants.
- Study notes: this file is a good example of how small OSABI modules compose generic ARM machinery rather than reimplementing unwinding/stepping.

## `sources/binutils-gdb/gdb/async-event.c`
- Purpose: deferred-execution infrastructure for GDB’s event loop. It separates async-signal-safe marking from later handler execution on the main loop.
- Important symbols: internal `async_signal_handler` and `async_event_handler` structs, handler lists, `async_signal_handlers_serial_event`, and APIs `create_*`, `mark_*`, `clear_*`, `invoke_async_signal_handlers`, `check_async_event_handlers`, `delete_*`.
- Dependencies: `ser-event.h` for wakeup fd/serial events, `top.h` for debug logging, `ui.h` for `current_ui`/`main_ui`, and event-loop debug helpers from included headers.
- Integration role: signal handlers call `mark_async_signal_handler`, which sets a ready flag and wakes the event loop via `serial_event_set`; the main loop later calls `invoke_async_signal_handlers`. Non-signal async sources use `mark_async_event_handler` and are polled with `check_async_event_handlers`.
- Risks: both handler registries are global linked lists with no visible locking, so correctness depends on GDB’s threading/signal model. `check_async_event_handlers` invokes only one ready event per call and does not auto-clear readiness; callbacks must clear themselves when appropriate. Signal marking intentionally uses only async-signal-safe logging paths.
- Study notes: signal-backed and generic event-backed handlers are deliberately similar but differ in wakeup strategy and current-UI handling.

## `sources/binutils-gdb/gdb/async-event.h`
- Purpose: public declarations for async signal/event handler creation and marking.
- Important symbols: opaque `async_signal_handler` and `async_event_handler`, callback typedefs `sig_handler_func` and `async_event_handler_func`, plus the lifecycle/marking APIs.
- Dependencies: `gdbsupport/event-loop.h` for `gdb_client_data` and surrounding event-loop types.
- Integration role: this is the small API surface consumed by other GDB subsystems that need deferred work without exposing list internals from `async-event.c`.
- Risks/study notes: the header documents an important semantic split: async event callbacks must clear their own marked state if they no longer need re-invocation, while signal handlers are cleared by the invocation path.

## `sources/binutils-gdb/gdb/auto-load.c`
- Purpose: implementation of GDB auto-loading for per-objfile scripts and `.debug_gdb_scripts` section entries, including security policy, per-program-space de-duplication, CLI plumbing, and diagnostics.
- Important symbols/configuration: `AUTO_SECTION_NAME`, `DEBUGLINK_SECTION_NAME`, booleans `debug_auto_load`, `auto_load_gdb_scripts`, `global_auto_load`, `auto_load_local_gdbinit`, strings `auto_load_dir`, `auto_load_safe_path`, per-pspace `auto_load_pspace_info`, and helpers like `file_is_auto_load_safe`, `auto_load_objfile_script`, `load_auto_scripts_for_objfile`, `auto_load_info_scripts`.
- Dependencies: extensive ties to objfile/program-space registries, extension-language abstraction (`extension_language_defn`), BFD section/debuglink APIs, CLI command registration, path utilities, regex/fnmatch, observers, and selftest registration.
- Integration role: on `new_objfile`, `load_auto_scripts_for_objfile` loads `foo-gdb.*` style scripts and parses `.debug_gdb_scripts`; on `all_objfiles_removed`, cached loaded-script state is cleared. It also exposes `set/show/info auto-load` commands and safe-path mutation commands.
- Security model: files must pass `file_is_auto_load_safe`, which matches against `auto_load_safe_path_vec`, supports `$datadir`/`$debugdir`, tilde expansion, canonicalized aliases, wildcard patterns, and emits one-time user guidance when blocked.
- Risks: behavior depends on path normalization details and fnmatch semantics; mismatches between raw and canonical paths can be subtle. Loaded-script de-duplication keys on `(name, language)` rather than fully canonical content, so different resolution contexts sharing a name may collapse. Section parsing treats malformed entries conservatively and stops on some corruption. Safety and search path are distinct; a script can be found but still refused.
- Study notes: this file mixes policy, storage, UI, and loading logic; the smallest conceptual slices are safe-path expansion/matching, per-pspace loaded-script tracking, objfile-associated filename loading, and section-entry execution.

## `sources/binutils-gdb/gdb/auto-load.h`
- Purpose: declarations and shared globals for the auto-load subsystem.
- Important symbols: debug macros `auto_load_debug_printf` and `AUTO_LOAD_SCOPED_DEBUG_ENTER_EXIT`, globals controlling startup/local-gdbinit behavior, observer token `auto_load_new_objfile_observer_token`, loading/info command entry points, and `file_is_auto_load_safe`.
- Dependencies: forward declarations for `objfile`, `program_space`, `extension_language_defn`, and observer token types; implementation relies on wider CLI/observer infrastructure defined elsewhere.
- Integration role: consumers use this header to trigger objfile script loading, query safety, or attach ordering dependencies through the exported observer token.
- Risks/study notes: several globals are intentionally mutable runtime policy knobs; callers must distinguish `global_auto_load` startup gating from language-specific enable flags.

## `sources/binutils-gdb/gdb/auxv.c`
- Purpose: AUXV acquisition, parsing, caching, printing, and `info auxv` command support.
- Important symbols: `procfs_xfer_auxv`, `ld_so_xfer_auxv`, `memory_xfer_auxv`, `generic_auxv_parse`, `default_auxv_parse`, `svr4_auxv_parse`, `target_read_auxv`, `target_auxv_search`, `default_print_auxv_entry`, and the per-inferior cache `auxv_info`.
- Dependencies: target transfer APIs, inferior/program-space registries, minimal-symbol lookup, built-in type info, memory readers/writers, ELF `AT_*` constants from `elf/common.h`, and observer hooks for cache invalidation.
- Integration role: `memory_xfer_auxv` is a target transfer helper for `TARGET_OBJECT_AUXV`; higher-level code uses cached `target_read_auxv()` and parser hooks from either `gdbarch` or `target_ops`. `info auxv` prints decoded entries through `gdbarch_print_auxv_entry`.
- Risks: `ld_so_xfer_auxv` depends on `_dl_auxv` symbol size/layout and relocated symbol accessibility; comments note PIE/valgrind limitations and fallback behavior. `auxv_all_objfiles_removed` compares `inf->pspace == current_program_space` rather than the `pspace` parameter, which is notable and worth checking in surrounding code. Parsing assumes pair layout with value-width alignment, with SVR4 needing distinct type width.
- Study notes: the file cleanly separates transport (`procfs` vs `_dl_auxv`), binary parsing, caching, and presentation. The attach-only preference for `_dl_auxv` is a deliberate startup-relocation tradeoff.

## `sources/binutils-gdb/gdb/auxv.h`
- Purpose: public AUXV API declarations for parsing, reading, searching, printing, and target transfer hookup.
- Important symbols: `default_auxv_parse`, `svr4_auxv_parse`, `target_read_auxv`, `target_read_auxv_raw`, both `target_auxv_search` overloads, `auxv_format`, `fprint_auxv_entry`, `default_print_auxv_entry`, and `memory_xfer_auxv`.
- Dependencies: `target.h` plus `gdb::byte_vector`/`std::optional` types from included transitive headers.
- Integration role: this is the interface layer between target code, architecture code overriding AUXV parsing/printing, and commands like `info auxv`.
- Risks/study notes: the header explicitly codifies that parsers return `0` end, `-1` malformed/short, `1` success; callers depend on that tri-state contract.

## `sources/binutils-gdb/gdb/avr-tdep.c`
- Purpose: full AVR architecture support: address-space modeling, register typing, prologue analysis, frame unwinding, calling convention, dummy calls, breakpoint encoding, DWARF register mapping, and an AVR-specific info command.
- Important symbols/configuration: register numbers/constants (`AVR_*`), memory-space markers (`AVR_IMEM_START`, `AVR_SMEM_START`, `AVR_MEM_MASK`), `avr_unwind_cache`, `avr_gdbarch_tdep`, address conversion helpers, `avr_scan_prologue`, frame callbacks, `avr_push_dummy_call`, address-class mapping for `flash`, and `avr_gdbarch_init`.
- Dependencies: broad `gdbarch` hooks, frame/unwind infrastructure, register cache, symbol lookup, remote target object reads (`TARGET_OBJECT_AVR`), builtin type creation, and BFD machine IDs to determine `call_length`.
- Integration role: `avr_gdbarch_init` installs nearly all AVR-specific behavior into `gdbarch`. The prologue scanner feeds both `skip_prologue` and frame unwinding. `avr_io_reg_read_command` is an extension command layered atop a remote target protocol convention.
- Risks: AVR has nonstandard address semantics and mixed units; code/program pointers differ from data pointers, and stack-return PCs are stored big-endian while most architecture state is little-endian. Prologue scanning is pattern-based and device/compiler-option sensitive (`-mcall-prologues`, interrupt/signal forms, `sbiw` absence), so new compiler output can break unwinding or prologue skipping. Memory-space masks are documented as compromised for large programs due to historical address-space conflicts.
- Study notes: this file is dense but organized around architecture responsibilities. Start with `avr_gdbarch_init`, then read the address conversion functions, `avr_scan_prologue`, frame unwind path, and finally dummy-call/return-value conventions.

## `sources/binutils-gdb/gdb/ax-gdb.c`
- Purpose: translates parsed GDB expressions into agent-expression bytecode for tracepoints, direct evaluation, return-address tracing, and target-side printf.
- Important symbols: many `gen_*` helpers for conversions, lvalue/rvalue handling, arithmetic, field access, and tracing; `require_rvalue`; expression-operation methods under `namespace expr`; top-level generators `gen_trace_for_expr`, `gen_eval_for_expr`, `gen_trace_for_var`, `gen_printf`; maintenance commands `maint agent`, `maint agent-eval`, `maint agent-printf`.
- Dependencies: expression tree classes, symbol/type/value systems, architecture hooks, tracepoint/trace-state-variable support, C++ lookup helpers, breakpoint/location parsing, `ax.h` bytecode emitters, and CLI command registration.
- Integration role: expression operation nodes call `generate_ax`, which recursively emit bytecode into `agent_expr`. The result is then analyzed/printed or used by tracepoint machinery. It bridges high-level language semantics to the limited agent VM instruction set.
- Semantics: the core abstraction is `axs_value`, which tracks whether a subexpression is an rvalue, memory lvalue, or register lvalue. Many helpers preserve or convert this state without prematurely fetching memory/register contents.
- Risks: deliberate limitations are documented in comments: no floating point, no side effects beyond TSV assignment, no convenience variables except trace state vars, limited aggregate/range handling, and heavy reliance on scalar-width assumptions. Errors are often surfaced only when a consumer forces rvalue conversion. Pointer/bitfield/namespace handling is specialized and easy to regress. Some logic depends on architecture hooks like `gdbarch_virtual_frame_pointer` and `gdbarch_gen_return_address`.
- Study notes: the best entry points are `require_rvalue`, `gen_usual_unary`, `gen_usual_arithmetic`, `gen_expr_binop_rest`, then the `expr::operation::generate_ax` family. The long comment near the top accurately describes the design constraints.

## `sources/binutils-gdb/gdb/ax-gdb.h`
- Purpose: public interface for GDB-to-agent-expression translation plus the static value descriptor used during code generation.
- Important symbols: `enum axs_lvalue_kind`, `struct axs_value`, and exported generators `gen_trace_for_expr`, `gen_trace_for_var`, `gen_trace_for_return_address`, `gen_eval_for_expr`, `require_rvalue`, `gen_printf`.
- Dependencies: `ax.h` for agent-expression types and GDB core forward declarations such as `expression`, `symbol`, `gdbarch`.
- Integration role: this header exposes the translation API to tracepoint/agent-expression consumers while hiding the large implementation details in `ax-gdb.c`.
- Risks/study notes: `axs_value` is the key mental model for the implementation. The header comment explains why bytecode generation must preserve lvalue/rvalue distinctions instead of eagerly fetching values, which is essential for understanding the `.`, `->`, `&`, and assignment handling in the implementation.
