## `sources/binutils-gdb/gdb/mi/mi-main.c`
- Purpose: main implementation of GDB/MI command execution, dispatch, context switching, result/error emission, and many concrete `-exec-*`, `-data-*`, `-thread-*`, `-trace-*`, and feature-reporting commands.
- Important symbols/config: global MI state includes `mi_async`/`mi_async_1`, `current_context`, `current_command_ts`, `do_timings`, and `mi_debug_p`; `mi_async_p()` gates async behavior with `target_can_async_p()`. `INIT_GDB_FILE` registers `set/show mi-async` and deprecated `target-async` aliases.
- Dependencies: tightly coupled to interpreter/UI (`mi_interp`, `ui_out`, `mi_out_put`), target/inferior control (`continue_1`, `interrupt_target_1`, `target_read`, `write_memory_with_notification`), frame/register/value printers, tracepoint APIs, and OS/process enumeration via `osdata`.
- Integration role: this is the MI control plane between parsed MI input (`mi_parse`) and core GDB services. `captured_mi_execute_command` and `mi_execute_command` own tokenized output records (`^done`, `^error`, `^connected`, async `+download`) and preserve MI semantics even when commands delegate to CLI.
- Risks: many MI commands still route through CLI wrappers (`mi_execute_async_cli_command` / `mi_execute_cli_command`), so MI behavior can inherit CLI quirks; several commands depend on mutable global context; option validation is strict but stateful interactions (`--all`, `--thread-group`, `--thread`, frame/language overrides) are easy regression points.
- Study notes: focus first on `mi_cmd_execute`, `mi_execute_command`, `mi_cmd_exec_continue`, register/memory commands, and `user_selected_context`; these explain most MI scoping, notification suppression, and result formatting behavior.

## `sources/binutils-gdb/gdb/mi/mi-main.h`
- Purpose: small public MI-internal header exposing execution helpers and shared MI state.
- Important symbols/config: declares `mi_load_progress`, `mi_print_timing_maybe`, `mi_async_p`, `mi_execute_cli_command`, breakpoint-output compatibility commands, and `mi_parse_thread_group_id`.
- Dependencies: depends only on `ui_file` and external MI/global notification state.
- Integration role: provides the minimal surface other GDB code can call to emit MI progress/timing or reuse MI parsing helpers without including `mi-main.c`.
- Risks: `mi_suppress_notification` is a global suppression bundle, so callers must treat it as ambient interpreter state rather than per-command local data.
- Study notes: read this with `mi-main.c`; nearly every declaration here corresponds to interpreter-facing cross-module hooks.

## `sources/binutils-gdb/gdb/mi/mi-out.c`
- Purpose: concrete `ui_out` backend that serializes structured output in MI syntax.
- Important symbols/config: `mi_ui_out::open/close`, `field_separator`, `do_field_string/fmt/signed/unsigned`, `rewind`, `put`, and `mi_out_new` are the core emission path. MI versions map to formatting flags in the constructor.
- Dependencies: built on `ui_out`, `ui_file`, interpreter names (`INTERP_MI*`), and string buffering via `string_file`.
- Integration role: converts higher-level tuple/list/field events into exact MI wire text like `name="value"` and nested `{}` / `[]`, and is used by `mi-main.c` for result records and notifications.
- Risks: many UI hooks are intentionally no-ops (`do_text`, `do_message`, `do_spaces`), so callers relying on richer terminal semantics will see nothing under MI; separator suppression is stateful and correctness depends on balanced `open/close`.
- Study notes: `do_table_*`, `do_begin/end`, and `put/rewind` explain how MI output is buffered before `^done` / `^error` lines are finalized.

## `sources/binutils-gdb/gdb/mi/mi-out.h`
- Purpose: class/interface definition for the MI `ui_out` implementation.
- Important symbols/config: `mi_ui_out` overrides the `ui_out` virtual surface, reports `do_is_mi_like_p() == true`, disables style escapes, tracks progress state, and computes MI-version-specific compatibility flags via `make_flags`.
- Dependencies: `ui-out.h`, `vector`, `ui_file`, `string_file`.
- Integration role: this is the ABI boundary between generic structured output producers and MI serialization.
- Risks: version-driven flags encode protocol compatibility behavior; changing `make_flags` or override coverage affects emitted breakpoint syntax and other MI consumers.
- Study notes: compare to `mi-out.c` for actual serialization; the header clearly shows which `ui_out` features MI intentionally supports or ignores.

## `sources/binutils-gdb/gdb/mi/mi-parse.c`
- Purpose: parser for raw MI command lines and argument vectors, including token extraction, MI-vs-CLI classification, and normalization of common execution-context options.
- Important symbols/config: `mi_parse_escape`, `mi_parse::parse_argv`, both `mi_parse` constructors, `set_thread_group`, `set_thread`, `set_frame`, `set_language`, and `mi_parse_print_values`.
- Dependencies: MI command table lookup (`mi_cmd_lookup`), CLI utilities (`skip_spaces`, `extract_arg`), and language resolution.
- Integration role: converts a raw command string or programmatic argument vector into a `mi_parse` object consumed by `mi-main.c`; strips `--all`, `--thread-group`, `--thread`, `--frame`, and `--language` before CLI-forwarded commands see them.
- Risks: parse failures in quoted strings or malformed escapes simply abandon `argv` building in `parse_argv`; command-line parsing is manual and sensitive to whitespace/token boundaries; duplicate context options throw immediately.
- Study notes: the split between `m_args` and lazily-built `argv` matters: CLI-routed commands use `args()`, true MI handlers often use parsed `argc/argv`.

## `sources/binutils-gdb/gdb/mi/mi-parse.h`
- Purpose: declaration of the MI parse object and timestamp/command-type metadata.
- Important symbols/config: `mi_timestamp`, `mi_command_type`, and `mi_parse` fields like `command`, `token`, `cmd`, `argv/argc`, `all`, `thread_group`, `thread`, `frame`, and `language`.
- Dependencies: `run-time-clock`, `chrono`, and `mi-cmds.h`.
- Integration role: shared data model passed from parser to dispatcher; carries both raw command identity and normalized user-selected context.
- Risks: `cmd_start` is a raw pointer owned externally; `argv` lifetime is managed manually; copy is disabled, so callers must respect move/ownership patterns.
- Study notes: read this before `mi-main.c`; it defines exactly what command-scoping state MI commands are allowed to consume.

## `sources/binutils-gdb/gdb/mi/mi-symbol-cmds.c`
- Purpose: MI-facing symbol query commands for line tables, functions, variables, types, and module-grouped symbol searches.
- Important symbols/config: `mi_cmd_symbol_list_lines`, `mi_symbol_info`, `parse_max_results_option`, `mi_info_functions_or_variables`, `mi_info_module_functions_or_variables`, and output helpers `output_debug_symbol` / `output_nondebug_symbol`.
- Dependencies: symbol tables (`symtab`, `objfiles`), source lookup, global/module symbol search helpers, and `mi_getopt` for option parsing.
- Integration role: exposes symbol database queries in structured MI output, separating debug symbols from minimal/nondebug symbols and grouping module results by module then source file.
- Risks: ordering assumptions matter: `mi_symbol_info` expects `global_symbol_searcher` results already grouped as debug first, then nondebug; module output helpers assume search results are sorted by module and symtab.
- Study notes: good entry points are `mi_cmd_symbol_info_functions` and `mi_cmd_symbol_info_modules`; they show the option grammar and expected MI result shapes.

## `sources/binutils-gdb/gdb/microblaze-linux-tdep.c`
- Purpose: Linux OSABI layer for MicroBlaze, adding Linux-specific breakpoint removal, shared-library handling, and signal-trampoline unwinding.
- Important symbols/config: `microblaze_linux_memory_remove_breakpoint`, `microblaze_linux_sigtramp_cache`, `microblaze_linux_sighandler_tramp_frame`, and `microblaze_linux_init_abi`.
- Dependencies: core MicroBlaze arch support, Linux ABI initialization, SVR4 solib support, tramp-frame unwinding, and target memory read/write hooks.
- Integration role: extends generic MicroBlaze architecture with Linux runtime behavior and registers itself with `gdbarch_register_osabi`.
- Risks: breakpoint removal deliberately refuses to restore shadow bytes if inferior code changed under the breakpoint; trampoline recognition depends on exact instruction patterns and fixed offsets into saved signal context.
- Study notes: read alongside `microblaze-tdep.c`; this file is narrow and mostly OSABI glue layered on top of the architecture core.

## `sources/binutils-gdb/gdb/microblaze-tdep.c`
- Purpose: primary target-dependent GDB architecture implementation for Xilinx MicroBlaze: register definitions, prologue analysis, frame unwinding, return-value ABI, single-step next-PC logic, DWARF register mapping, and gdbarch initialization.
- Important symbols/config: instruction-shape macros (`IS_UPDATE_SP`, `IS_SPILL_REG`, etc.), `microblaze_analyze_prologue`, `microblaze_skip_prologue`, `microblaze_frame_cache`/`microblaze_frame_unwind`, `microblaze_return_value`, `microblaze_get_next_pcs`, `dwarf2_to_reg_map`, and `microblaze_gdbarch_init`.
- Dependencies: disassembler/opcodes support, frame/unwind infrastructure, target descriptions from generated feature files, remote protocol g-packet guessing, and OSABI extension hooks.
- Integration role: this is the architecture backbone for MicroBlaze in GDB; it wires register names/types, breakpoints, stepping, unwinders, frame base logic, and return-value conventions into `gdbarch`.
- Risks: prologue analysis is heuristic and explicitly sensitive to compiler-generated instruction sequences; `microblaze_get_next_pcs` handles delay slots and `imm` prefix state manually, so branch-stepping bugs are plausible if instruction decoding evolves.
- Study notes: start with `microblaze_gdbarch_init`, then read `microblaze_analyze_prologue` and `microblaze_get_next_pcs`; those contain most architecture-specific reasoning.

## `sources/binutils-gdb/gdb/microblaze-tdep.h`
- Purpose: shared declarations for MicroBlaze target support.
- Important symbols/config: `microblaze_regnum` enum defines canonical register numbering and special aliases (`SP`, return value, arg regs, core-reg count); `microblaze_frame_cache` carries frame analysis results; `MICROBLAZE_REGISTER_SIZE` and `MICROBLAZE_BREAKPOINT` define ABI constants.
- Dependencies: `gdbarch.h` and consumers in the corresponding `.c` files.
- Integration role: stable local contract between generic architecture wiring and MicroBlaze-specific runtime logic.
- Risks: enum values are ABI-critical for remote packets, unwinding, and register access; `MICROBLAZE_NUM_CORE_REGS` is derived mid-enum and used by target-description validation.
- Study notes: keep this open while reading `microblaze-tdep.c`; most magic register numbers there resolve to this enum.

## `sources/binutils-gdb/gdb/mingw-hdep.c`
- Purpose: Windows/MinGW host support for GDB, covering executable path discovery, `select` emulation, console color/style handling, codepage decisions, console-sharing checks, SIGINT handling, and binary output mode.
- Important symbols/config: `gdb_select`, `windows_initialize_console`, `gdb_get_ncolors`, `gdb_console_fputs`, `mingw_get_codeset`, `sharing_input_terminal`, `install_sigint_handler`, and console globals like `mingw_use_console_color_apis`, `hstdout`, `norm_attr`, `orig_console_mode`.
- Dependencies: Win32 APIs (`WaitForMultipleObjects`, console APIs, process list APIs), GDB serial abstraction, style/curses support, inferior/terminal handling.
- Integration role: host-adaptation layer that makes GDB’s event loop and styled output behave reasonably on Windows consoles despite non-POSIX semantics.
- Risks: `gdb_select` only emulates read/except handling and asserts against writefds usage; style rendering in `gdb_console_fputs` is stateful and byte-oriented, so multibyte output and partial SGR parsing are delicate.
- Study notes: `gdb_select` and `gdb_console_fputs` are the main behavior-heavy routines; the rest is mostly lifecycle/setup glue around them.

## `sources/binutils-gdb/gdb/minidebug.c`
- Purpose: support for loading compressed `.gnu_debugdata` MiniDebugInfo from an object file and exposing it as a lazily-decompressed BFD.
- Important symbols/config: `gnu_debug_key` caches the decompressed BFD per enclosing BFD; under `HAVE_LIBLZMA`, `gdb_lzma_stream`, `lzma_open`, and `gdb_lzma_stream::read/stat` implement blockwise decompression from the section.
- Dependencies: BFD/iovec abstractions, objfile/symfile layers, optional `liblzma`, and a registry attached to `bfd`.
- Integration role: enables separate debug info embedded inside binaries to participate in normal symbol loading via `find_separate_debug_file_in_section`.
- Risks: feature is compile-time optional; without LZMA support it only warns. The stream keeps one decompressed block cached, so correctness depends on `lzma_index` metadata and repeated block lookup.
- Study notes: the interesting path is `find_separate_debug_file_in_section` -> `gdb_bfd_openr_iovec` -> `gdb_lzma_stream::read`; this is a clean example of on-demand decompression plumbing.

## `sources/binutils-gdb/gdb/minsyms.c`
- Purpose: implementation of GDB minimal symbol tables: creation, compaction, hashing, lookup by name/PC, function/type classification, GNU ifunc/trampoline handling, and installation of minsym tables into objfiles.
- Important symbols/config: name hashing (`msymbol_hash`, `msymbol_hash_iw`), lookup helpers (`lookup_minimal_symbol*`, `find_minimal_symbol`, `lookup_minimal_symbol_by_pc_section`), `minimal_symbol_reader::record_full/install`, compaction/hash-table rebuild helpers, and `minimal_symbol_install_worker` for parallel name/hash computation.
- Dependencies: objfiles, symtabs, demangling, language-specific name matchers, inferior/target function-descriptor resolution, overlays, TLS translation, and GDB’s parallel-for/thread utilities.
- Integration role: this is the fast symbol index used when full debug info is absent or too expensive, and it also underpins many fallback lookups even when richer symbols exist.
- Risks: correctness depends on address-sorted minsym arrays and subtle ranking rules (external vs file-local vs trampoline, text vs ifunc vs zero-sized symbols, section matching, overlapping sizes). Parallel install updates demangled names and hashes with locking around shared per-BFD state.
- Study notes: read `lookup_minimal_symbol`, `lookup_minimal_symbol_by_pc_section`, and `minimal_symbol_reader::install` first; together they explain minsym lifecycle from ingestion to hot-path lookup.

## `sources/binutils-gdb/gdb/minsyms.h`
- Purpose: public API for minimal symbol handling.
- Important symbols/config: `bound_minimal_symbol`, `minimal_symbol_reader`, `lookup_msym_prefer`, and lookup/query APIs such as `lookup_minimal_symbol`, `lookup_minimal_symbol_text`, `lookup_minimal_symbol_by_pc_section`, `for_each_minimal_symbol`, and `find_minsym_type_and_address`.
- Dependencies: `function-view`, `deque`, objfile/program-space/type forward declarations.
- Integration role: defines how other GDB subsystems create minsym tables and query them without touching objfile internals directly.
- Risks: many APIs return lightweight wrappers or raw pointers into objfile-owned storage; callers must not assume standalone ownership or persistence across minsym-table rebuilds.
- Study notes: the header is a good map of minsym capabilities; pair it with `minsyms.c` to understand which lookups are linkage-name-only versus demangled-name aware.

## `sources/binutils-gdb/gdb/mips-fbsd-nat.c`
- Purpose: native FreeBSD/MIPS register fetch/store target.
- Important symbols/config: `mips_fbsd_nat_target` overrides `fetch_registers` and `store_registers`; helpers `getregs_supplies` and `getfpregs_supplies` define which register ranges come from `PT_GETREGS` vs `PT_GETFPREGS`.
- Dependencies: FreeBSD `ptrace`, machine register structs, generic FreeBSD native target base, regcache, and MIPS/FreeBSD register supply-collect helpers.
- Integration role: bridges ptrace register sets to GDB’s regcache for live native debugging on FreeBSD/MIPS, and registers itself with `add_inf_child_target`.
- Risks: relies on architecture-specific register numbering from `mips_regnum(gdbarch)` matching kernel register structs; partial register updates still fetch-modify-store whole kernel register blocks.
- Study notes: very focused file; the key detail is the split between GPR and FPR ptrace APIs and the reuse of shared `mips_fbsd_supply_*` / `collect_*` translators.
