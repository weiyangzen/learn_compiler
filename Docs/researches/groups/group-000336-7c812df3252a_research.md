## `sources/binutils-gdb/gdb/p-lang.h`
Purpose: Pascal language front door for GDB. It declares Pascal-specific type/value classification helpers and the `pascal_language` subclass of `language_defn`, which supplies Pascal-aware parsing, type printing, value printing, string detection, and language metadata.

Important symbols/configuration:
- `pascal_is_string_type` / `is_pascal_string_type`: classify compiler-specific Pascal string layouts and expose byte offsets/sizes for length and payload.
- `pascal_main_name`: Pascal entry-point naming hook.
- `pascal_object_is_vtbl_ptr_type` / `pascal_object_is_vtbl_member`: object-pascal/C++-style vtable heuristics.
- `pascal_language`: overrides `name`, `natural_name`, `filename_extensions`, `parser`, type/value printers, `is_string_type_p`, case sensitivity, and range-check defaults.
- Private helpers split Pascal type formatting into base/prefix/suffix/function-arg/derivation pieces.

Dependencies:
- GDB core language interfaces: `language_defn`, `type`, `value`, `parser_state`, `ui_file`, print option structs.
- Downstream implementations live in `p-lang.c`, `p-typeprint.c`, and `p-valprint.c`.

Integration role:
- This is the contract tying Pascal support into the generic language subsystem.
- Other GDB code can treat Pascal as a normal `language_defn` while delegating formatting/parsing quirks here.

Risks:
- String layout API assumes byte-aligned fields; comment explicitly notes misbehavior for non-`TARGET_CHAR_BIT`-aligned layouts.
- `name_of_this()` returns `"this"` even for Pascal; worth checking against actual language semantics.
- Object/vtable helpers suggest Pascal support reuses C++ object model assumptions.

Study notes:
- Read this together with `language.h` to see each override’s runtime meaning.
- The most important extension points are parser/value/type printing and string classification.

## `sources/binutils-gdb/gdb/p-typeprint.c`
Purpose: Implements Pascal type pretty-printing for GDB, including Pascal syntax for pointers, arrays, functions/procedures, records/classes, unions/case variants, enums, sets, and Object Pascal methods.

Important symbols/configuration:
- `pascal_language::print_type`: orchestrates prefix/name/base/suffix printing.
- `print_typedef`: emits Pascal `type X = ...;`.
- `type_print_varspec_prefix` / `type_print_varspec_suffix`: encode Pascal declarator syntax such as `^`, `array [...] of`, `function`, `procedure`.
- `print_func_args`, `type_print_func_varspec_suffix`, `type_print_method_args`: argument/result formatting and crude demangling of encoded method names.
- `type_print_base`: main dispatcher over `TYPE_CODE_*`, including record/class layout, access sections, methods, enums, ranges, sets, strings.
- `type_print_derivation_info`: base-class list printing.

Dependencies:
- Uses GDB type model (`type`, fields, baseclass macros, fn-field macros), styling/output (`ui_file`, CLI styles), demangling support, and language utilities like `check_typedef`.
- Depends on declarations from `p-lang.h`.

Integration role:
- Supplies the Pascal implementation behind `language_defn::print_type` and `print_typedef`.
- Shared by user-visible commands that display symbols/types in Pascal syntax.

Risks:
- Method arg decoding is ad hoc, manually parsing digit-prefixed encoded names; fragile across compilers/ABIs.
- Multiple comments admit uncertainty or compiler-specific behavior (`TYPE_FIELD_NAME seems invalid`, constructor/destructor detection “GNU C++ specific”).
- Pascal object printing clearly reuses C++ metadata (`HAVE_CPLUS_STRUCT`, access qualifiers, vptr skipping), so output fidelity depends on debug info conventions.
- `TYPE_CODE_RANGE` assumes constant bounds and directly prints scalar bounds.

Study notes:
- The show/level contract matters: negative/zero/positive `show` changes whether full inline definitions are emitted.
- Pascal syntax here is declaration-oriented, not C-like; prefix/suffix helpers are the key to reading control flow.

## `sources/binutils-gdb/gdb/p-valprint.c`
Purpose: Implements Pascal value printing, including arrays, Pascal strings, pointers, sets, object fields, vtables, and static-member display policy.

Important symbols/configuration:
- `p_decorations`: Pascal boolean/set/scalar textual decorations for `generic_value_print`.
- `pascal_language::value_print_inner`: main `TYPE_CODE_*` dispatcher for runtime values.
- `pascal_language::value_print`: outer wrapper that forces ref dereference and optionally prefixes pointer/reference types.
- `pascal_object_is_vtbl_ptr_type` / `pascal_object_is_vtbl_member`: vtable layout tests based on type names and nested pointer/array shapes.
- `pascal_object_print_value_fields`, `pascal_object_print_value`, `pascal_object_print_static_field`: recursive object/class field printers with duplicate-virtual-base and static-recursion suppression.
- `INIT_GDB_FILE (pascal_valprint)`: registers `set/show print pascal_static-members`.

Dependencies:
- Heavy use of GDB value/type APIs, memory reads, symbol lookup, minimal symbols, demangling, generic printing, and obstacks.
- Calls `pascal_is_string_type` for compiler-specific string layouts and `pascal_language::printstr` for display.
- Uses `cp-abi`/`cp-support` because Pascal object support piggybacks on C++-style vtable metadata.

Integration role:
- Backend for Pascal runtime printing in expression evaluation, `print`, pretty output, and object inspection.
- Bridges low-level memory layout to Pascal surface syntax.

Risks:
- Pascal string support is explicitly Free Pascal-specific in comments.
- Manual heap allocation with `xmalloc`/`xfree` during string fetch is simple but old-style.
- Duplicate virtual-base suppression and static-member recursion depend on global obstacks; correctness is stateful and subtle.
- `pascal_vtbl_ptr_name` hardcodes `__vtbl_ptr_type`; compiler/debug-info drift would break vtable detection.
- Some paths fall back to `error` on unknown type codes, so malformed debug info can become user-facing failures.

Study notes:
- Separate the three string cases: array-of-char, pointer-to-char, and compiler-specific Pascal string records.
- The object printer is effectively a specialized structure printer with extra baseclass and static-cycle handling.

## `sources/binutils-gdb/gdb/pager.h`
Purpose: Declares `pager_file`, a `ui_file` wrapper that adds output paging, wrapping, indentation-aware line buffering, and style propagation.

Important symbols/configuration:
- `pager_file : public wrapped_file<ui_file_up>`.
- Overrides `write`, `puts`, `emit_style_escape`, `flush`, `wrap_here`, `puts_unfiltered`, `vprintf`.
- Private helpers: `prompt_for_continue`, `check_for_overfull_line`, `flush_wrap_buffer`, `set_stream_style`.
- State:
  - `m_wrap_buffer`, `m_wrap_indent`, `m_wrap_column` for deferred wrapping.
  - `m_applied_style`, `m_wrap_style`, `m_stream_style` for ANSI/style synchronization.
  - `m_paging` to temporarily bypass normal wrap-buffer behavior during pager prompts.

Dependencies:
- Built on `ui-file.h` abstractions and style objects (`ui_file_style`).
- Assumes underlying `m_stream` may or may not support style escapes.

Integration role:
- Central output adapter for paginated CLI/UI rendering.
- Preserves styling while delaying wraps and prompting when screen space is exhausted.

Risks:
- Style state is split across buffered vs flushed content; bugs here would show as ANSI/style leakage around wraps/prompts.
- `m_paging` changes method behavior implicitly, so reentrancy or nested paging paths are sensitive.
- Header exposes behavior but not policy constants, so line-counting rules live elsewhere.

Study notes:
- The important design choice is deferred output: characters can be counted before they are flushed.
- `puts_unfiltered` explicitly flushes the wrap buffer first, which is a useful clue for callers needing raw output.

## `sources/binutils-gdb/gdb/parse.c`
Purpose: Core expression parsing driver for GDB. It chooses parse context/language, creates `parser_state`, invokes a language parser, supports completion, symbol/history/register resolution, and provides numeric helper routines.

Important symbols/configuration:
- Debug toggles: `expressiondebug`, `parser_debug`, with `show_*` handlers and `INIT_GDB_FILE (parse)` registration.
- `innermost_block_tracker::update`: narrows lexical context while parsing.
- Completion helpers: `expr_complete_tag::complete`, `parser_state::mark_struct_expression`, `mark_completion_tag`.
- Parser-state utilities: `push_c_string`, `push_symbol`, `push_dollar`, `parse_error`.
- `find_template_name_end`: scans nested C++ template syntax conservatively.
- `parse_exp_in_context`: main parse pipeline; finds context block/pc, picks language, constructs `parser_state`, invokes `lang->parser`, tolerates completion-mode parse exceptions, finalizes expression.
- Public APIs: `parse_exp_1`, `parse_expression`, `parse_expression_with_language`, `parse_expression_for_completion`.
- Numeric helpers: `parse_float`, `fits_in_type` overloads.
- `parser_fprintf`: redirects parser debug output to GDB’s stream layer.

Dependencies:
- Expression IR (`expression`, `expop`), symbol/block/frame/source infrastructure, current language management, target float conversion, completion tracker, minimal symbol lookup, register name mapping.
- Includes `c-exp.h`, but parser dispatch is language-generic through `language_defn::parser`.

Integration role:
- This is the shared frontend glue between language-specific parsers and GDB’s generic expression engine.
- It also centralizes error reporting and completion setup.

Risks:
- Language auto-detection intentionally uses the provided block only, not current frame, which avoids one class of bugs but can surprise callers.
- Completion-mode exception handling returns partial success if any expression ops were emitted; downstream code must tolerate incomplete expressions.
- `push_dollar` multiplexes history, registers, internal vars, regular symbols, and minimal symbols in one path; ordering affects user-visible name resolution.
- `find_template_name_end` is heuristic and intentionally rejects many constructs.

Study notes:
- The key object lifecycle is `parser_state` -> language parser fills operations -> `release()` yields final `expression`.
- Watch how lexical context and current language are managed with scoped restoration; parsing is not purely functional.

## `sources/binutils-gdb/gdb/parser-defs.h`
Purpose: Shared parser-side definitions used by generated/manual expression parsers: builder/state objects, completion helpers, token structs, and parsing utility declarations.

Important symbols/configuration:
- `expr_builder`: owns in-progress `expression_up`, exposes `set_operation`, `release`, `gdbarch`, `language`.
- `expr_complete_structop` and `expr_complete_tag`: completion-state objects used during parse-time TAB completion.
- `parser_state : public expr_builder`: central mutable parser context carrying input pointers, context block/pc, arglist nesting, operation stack, completion state, flags, and helpers like `push`, `push_new`, `pop`, `wrap`, `parse_error`.
- Token/container structs: `stoken`, `typed_stoken`, `stoken_vector`, `ttype`, `symtoken`, `objc_class_str`.
- Declares parser utilities: `find_template_name_end`, `copy_name`, `parse_float`, `fits_in_type`, `parser_fprintf`, `parser_debug`.

Dependencies:
- Expression subsystem (`expression.h`, `expop.h`), symbol/block types, language and internal variable concepts, completion framework.

Integration role:
- Defines the interface that yacc/bison parsers and shared parser code use to emit expression operations without manually constructing final expression trees upfront.
- Encodes parser-global behaviors like comma termination, void context, and debug/completion modes.

Risks:
- `parser_state` uses a manual operation stack and raw parser pointers (`lexptr`, `prev_lexptr`); parser actions must maintain invariants carefully.
- `mark_completion`/`mark_struct_expression` assert that only one completion state is installed.
- `push_new` stores operations directly in `std::vector`; action ordering is the parse tree construction mechanism.

Study notes:
- This file is the best map of parser architecture: parse actions push ops, later grammar reductions `wrap`/`wrap2`, and the final parser installs a root op.
- `arglist_len` plus `m_funcall_chain` is how nested call arity is tracked without recursive parser objects.

## `sources/binutils-gdb/gdb/posix-hdep.c`
Purpose: POSIX host support shims for generic GDB runtime behavior: `select`, console output fallback, terminal color detection, tty-sharing detection, and SIGINT handler installation.

Important symbols/configuration:
- `gdb_select`: thin wrapper over libc `select`.
- `gdb_console_fputs`: always returns `0`, meaning use default stdio behavior on POSIX.
- `gdb_get_ncolors`: terminal capability query via `tgetnum("Co")`.
- `sharing_input_terminal`: Linux/SunOS `/proc/<pid>/fd/0` check via `is_gdb_terminal`, else `TRIBOOL_UNKNOWN`.
- SIGINT logic:
  - `current_handler`
  - `handler_wrapper`: reinstalls itself and preserves `errno`.
  - `install_sigint_handler`: sets wrapper and swaps active callback.

Dependencies:
- Event loop/select support, inferior/terminal helpers, curses/termcap, signal handling.

Integration role:
- Provides portable host hooks used by higher-level terminal, event-loop, and inferior-management code.
- Keeps POSIX implementation minimal while matching host-dependent interfaces used elsewhere.

Risks:
- `signal`-based reinstalling handler is simpler than `sigaction`; behavior can vary by platform.
- `sharing_input_terminal` is only implemented for Linux/Sun procfs paths.
- `gdb_get_ncolors` depends on curses/termcap initialization elsewhere.

Study notes:
- Despite the “MinGW” wording in the file header comment, the implementation shown is clearly POSIX-oriented.
- This file is mainly glue; the interesting logic is the SIGINT wrapper and partial terminal-sharing detection.

## `sources/binutils-gdb/gdb/ppc-fbsd-nat.c`
Purpose: FreeBSD native register access for PowerPC targets, plus kernel-VM PCB recovery support.

Important symbols/configuration:
- `ppc_fbsd_nat_target : fbsd_nat_target` overriding `fetch_registers` and `store_registers`.
- Register transfer helpers:
  - `supply_gregset`, `fill_gregset`
  - `supply_fpregset`, `fill_fpregset`
- `getfpregs_supplies`: identifies whether a requested regno belongs to FP state.
- `ppcfbsd_supply_pcb`: reconstructs register cache state from a FreeBSD `pcb`.
- `INIT_GDB_FILE (ppcfbsd_nat)`: registers native target and BSD KVM support.

Dependencies:
- FreeBSD ptrace API (`PT_GETREGS`, `PT_SETREGS`, `PT_GETFPREGS`, `PT_SETFPREGS`), PPC regset helpers from `ppc-fbsd-tdep.*`, `regcache`, `bsd-kvm`.
- PPC target-dependent register numbering from `ppc-tdep.h`.

Integration role:
- Bridges FreeBSD kernel/user register layouts into GDB’s regcache for live native debugging and kernel memory image debugging.

Risks:
- `getfpregs_supplies` asserts presence of an FPU, with comment acknowledging problematic variants like E500.
- PCB reconstruction only supplies a subset of registers and assumes specific saved-register layout (`gp14..gp31` from `pcb_context`).
- ptrace failures are fatal via `perror_with_name`.

Study notes:
- Compare this with `ppc-fbsd-tdep.c` to see how low-level regset descriptions drive supply/collect helpers.
- `ppcfbsd_supply_pcb` is specialized for crash/kernel contexts, not normal ptrace live state.

## `sources/binutils-gdb/gdb/ppc-fbsd-tdep.c`
Purpose: FreeBSD PowerPC target description layer: regset layouts, sigtramp unwinding, ABI initialization, core-note section mapping, return-value policy, and TLS address resolution.

Important symbols/configuration:
- Static `ppc_reg_offsets` tables for 32-bit and 64-bit FreeBSD layouts.
- Regset singletons:
  - `ppc32_fbsd_gregset`, `ppc64_fbsd_gregset`
  - `ppc32_fbsd_fpregset`
  - accessors `ppc_fbsd_gregset`, `ppc_fbsd_fpregset`
- `ppcfbsd_iterate_over_regset_sections`: maps `.reg` / `.reg2` core sections to regsets and sizes.
- Sigtramp unwinding:
  - `ppcfbsd_sigtramp_frame_sniffer`
  - `ppcfbsd_sigtramp_frame_cache`
  - `..._this_id`, `..._prev_register`
  - `ppcfbsd_sigtramp_frame_unwind`
- ABI hooks:
  - `ppcfbsd_return_value`
  - `ppcfbsd_get_thread_local_address`
  - `ppcfbsd_init_abi`
- `INIT_GDB_FILE (ppcfbsd_tdep)`: OSABI registration.

Dependencies:
- PPC generic/64-bit tdep layers, FreeBSD ABI helpers, SVR4 solib hooks, frame-unwind/trad-frame machinery, ELF/core infrastructure.

Integration role:
- Defines how FreeBSD PPC binaries/core files are interpreted by GDB at the architecture layer.
- Native code (`ppc-fbsd-nat.c`) depends on the regset accessors declared here.

Risks:
- Sigtramp detection is instruction-pattern based (`li r0,SYS_sigreturn`; `sc`) and keyed by hardcoded page/offset assumptions.
- TLS lookup uses fixed offsets and register numbers split by word size.
- 32-bit and 64-bit paths differ materially in trampoline, solib, and function-pointer handling.

Study notes:
- The regset offsets are ABI-critical; this file is the authoritative mapping for FreeBSD PPC register notes.
- The sigtramp logic is a good example of unwinders built from kernel/userland ABI contracts rather than symbols.

## `sources/binutils-gdb/gdb/ppc-fbsd-tdep.h`
Purpose: Small interface header exposing FreeBSD/PPC regset accessors.

Important symbols/configuration:
- `const struct regset *ppc_fbsd_gregset (int);`
- `const struct regset *ppc_fbsd_fpregset (void);`

Dependencies:
- Forward declaration of `regset`; implementations in `ppc-fbsd-tdep.c`.

Integration role:
- Shared boundary between target-dependent/native code and regset layout providers.

Risks:
- Minimal file; correctness depends entirely on the implementation/source of the returned singleton regsets.

Study notes:
- Use this as the linkage point when tracing how native ptrace code chooses the right regset description for word size.

## `sources/binutils-gdb/gdb/ppc-linux-nat.c`
Purpose: Large native GNU/Linux PowerPC backend handling register fetch/store across many PPC register families, target description discovery, auxiliary vector parsing, and hardware breakpoint/watchpoint management across threads.

Important symbols/configuration:
- Kernel-interface compatibility definitions for absent ptrace constants and HWDEBUG structs.
- Regset/storage types:
  - `gdb_vrregset_t`, `gdb_vsxregset_t`, `gdb_evrregset_t`
- Capability flags:
  - `have_ptrace_getsetvsxregs`
  - `have_ptrace_getvrregs`
  - `have_ptrace_getsetevrregs`
  - `have_ptrace_getsetregs`
  - `have_ptrace_getsetfpregs`
- Per-thread/process state:
  - `arch_lwp_info` with `debug_regs_stale`
  - `ppc_linux_process_info` with requested HW breakpoints/watchpoints
  - `m_installed_hw_bps` tracking per-thread installed HWDEBUG slots
- `ppc_linux_dreg_interface`: one-time detection of `HWDEBUG` vs legacy `DEBUGREG` vs unavailable.
- Register transfer pipeline:
  - address mapping `ppc_register_u_addr`
  - individual/specialized fetch/store for VSX, AltiVec, SPE, regsets, GP/FP, whole PPC state
  - `supply_gregset` / `fill_gregset` and FP equivalents
- Target methods:
  - `fetch_registers`, `store_registers`
  - `read_description`, `auxv_parse`
  - watchpoint/breakpoint capability and insert/remove methods
  - thread/process lifecycle hooks: `low_new_thread`, `low_new_fork`, `low_new_clone`, `low_init_process`, `low_forget_process`, `low_prepare_to_resume`, `low_delete_thread`
  - stop reason hooks: `low_stopped_by_watchpoint`, `low_stopped_data_address`
- Watchpoint condition acceleration:
  - `can_use_watchpoint_cond_accel`, `calculate_dvc`, `check_condition`, `num_memory_accesses`
- `INIT_GDB_FILE (ppc_linux_nat)`: registers the linux native target.

Dependencies:
- Linux ptrace, procfs/uio, Linux-native thread/process infrastructure, PPC target descriptions/regsets/features, expression evaluation (`expop.h`) for condition analysis, hwcap/auxv support.
- Relies heavily on PPC-specific tdep helpers from `ppc-linux-tdep.h` and `arch/ppc-linux-*`.

Integration role:
- This is the native runtime implementation for PPC Linux: it synchronizes kernel ptrace state with regcache, selects featureful target descriptions, and virtualizes hardware debug resources across all LWPs in a process.
- It sits at the intersection of architecture, OS, and multi-threaded debugger control.

Risks:
- Many fallback paths depend on interpreting `errno == EIO`/`ENODATA` as feature absence; wrong errno semantics would disable capabilities session-wide.
- Global `have_ptrace_*` flags are process-wide/session-wide, not per inferior.
- Debug register management is stateful across process/thread maps and stop/resume hooks; missed stale marking would desynchronize installed vs requested watchpoints.
- Condition acceleration only recognizes equality against a constant and relies on expression evaluation side effects/chains; comments note inferior-call detection is incomplete.
- Legacy debugreg interface supports only one watchpoint and has architecture-specific flag encoding.
- Register fetch/store paths combine many ABI families; incorrect regset availability or tdep numbering would silently zero or skip registers in some cases.

Study notes:
- Read this in layers:
  1. Basic register I/O (`fetch_register`, `store_register`, GP/FP wrappers).
  2. Extended regsets (VSX/VMX/SPE/HTM/etc.).
  3. Target description discovery in `read_description`.
  4. Debug register subsystem (`ppc_linux_dreg_interface` + process/thread state + resume-time installation).
- The most nontrivial subsystem is deferred watchpoint installation: GDB records requested state per process, marks threads stale, and only mutates kernel debug registers right before resume.
