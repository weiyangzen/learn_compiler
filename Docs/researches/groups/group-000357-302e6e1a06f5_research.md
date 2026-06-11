## `sources/binutils-gdb/gdb/sparc64-sol2-tdep.c`
- Purpose: Solaris/UltraSPARC GDB target glue. It binds Solaris core-file register layouts, Solaris signal-trampoline unwinding, and Solaris-specific ABI hooks onto the generic SPARC64 target code.
- Important symbols: `sparc64_sol2_gregmap`/`sparc64_sol2_fpregmap` encode Solaris `<sys/regset.h>` offsets; `sparc64_sol2_sigtramp_frame_cache` reconstructs saved registers from `ucontext_t`; `sparc64_sol2_init_abi` installs regsets, unwinder, SVR4 solib handling, PLT size, and disables software next-PC stepping.
- Dependencies: generic frame/unwind APIs, `trad-frame`, `sol2-tdep.h`, `sparc64-tdep.h`, and `solib-svr4.h`. The regset supply/collect callbacks are thin wrappers over generic SPARC64 helpers.
- Integration role: registered via `gdbarch_register_osabi(..., GDB_OSABI_SOLARIS, ...)`, so this file is the Solaris OSABI overlay on top of the base SPARC64 architecture.
- Risks: many offsets and sizes are hard-coded ABI facts (`ucontext` member offsets, gregset/fpregset sizes, register-window flush flag location). If Solaris kernel/user ABI layouts drift, unwind and core register reconstruction break silently.
- Study notes: the sigtramp path is the main Solaris-specific logic; compare it against `sparc64-tdep.c` for the generic unwind/register behavior it extends.

## `sources/binutils-gdb/gdb/sparc64-tdep.c`
- Purpose: primary SPARC64 target-dependent implementation for GDB. It covers ADI support, register and pseudo-register modeling, frame unwinding, calling convention argument/return marshalling, ABI setup, and gregset/fpregset translation.
- Important symbols: ADI state lives in `adi_stat_t`, `sparc64_adi_info`, and `adi_proc_list`; command entry points are `adi_examine_command` and `adi_assign_command`. ABI/register machinery centers on `sparc64_register_type`, `sparc64_pseudo_register_read/write`, `sparc64_store_arguments`, `sparc64_return_value`, `sparc64_frame_unwind`, and `sparc64_init_abi`.
- Dependencies: broad GDB internals including regcache, frame APIs, DWARF CFI, target descriptions, auxv, CLI command registration, inferior `/proc` file I/O, and shared SPARC helpers from `sparc-tdep`.
- Integration role: this is the base SPARC64 architecture layer used by OS-specific files such as Solaris/FreeBSD/NetBSD tdep code; it also installs user-visible `adi` commands and address-bit normalization for tagged pointers.
- Risks: the file mixes multiple concerns, so regressions can cross CLI, unwinding, and ABI behavior. `sparc64_pseudo_register_write` ORs subfields into `%state` without clearing old bits first, so correctness depends on caller-provided values and prior register state. ADI support depends on Solaris-like `/proc/<pid>/adi/*` files and cached per-process state keyed by `inferior_ptid.pid()`.
- Study notes: read in three passes: ADI subsystem, ABI/register model, then regset supply/collect helpers. The floating-argument code and pseudo-register packing are the densest parts.

## `sources/binutils-gdb/gdb/sparc64-tdep.h`
- Purpose: SPARC64 target header exposing constants, register numbers, ABI helpers, and OS-specific regmap externs.
- Important symbols: `BIAS` (`2047`) defines the 64-bit SPARC stack bias; `enum sparc64_regnum` and `enum sparc64_pseudo_regnum` establish raw/pseudo register numbering; `SPARC64_PSTATE_*` macros describe processor-state bits; function declarations export ABI init and gregset/fpregset translators.
- Dependencies: builds on `sparc-tdep.h` and forward declarations for frame/regcache/gdbarch types.
- Integration role: shared contract between generic SPARC64 code and OSABI overlays like Solaris, FreeBSD, and NetBSD.
- Risks: macro aliasing of `r_tstate_offset` and `r_fprs_offset` onto legacy names is convenient but couples this header tightly to `sparc_gregmap` field naming. Register numbering here must stay consistent with raw register name/type tables in `sparc64-tdep.c`.
- Study notes: treat this as the map for the rest of the SPARC64 target files; the pseudo-register enum values are offsets into the pseudo-register namespace, not absolute cooked regnums.

## `sources/binutils-gdb/gdb/split-name.c`
- Purpose: utility to split qualified symbol names into module/class components using language-aware rules.
- Important symbols: `split_name(const char *, split_style)` returns `std::vector<std::string_view>` and supports `CXX` (`::` with `cp_find_first_component`) and `DOT_STYLE` (`.` for Ada/Go/D).
- Dependencies: `cp-support.h` for template-aware C++ component parsing, plus C string scanning.
- Integration role: reusable helper for symbol/name handling code that needs structural components without copying strings.
- Risks: returned `string_view`s alias the caller-owned input string, so lifetime must outlive the result. The C++ path assumes `cp_find_first_component` stops on a `:` pair and asserts that structure.
- Study notes: the function is intentionally non-owning and minimal; the C++ branch is smarter than a raw `strstr("::")` split because it delegates template-aware scanning.

## `sources/binutils-gdb/gdb/split-name.h`
- Purpose: declaration header for name-splitting support and the `split_style` enum.
- Important symbols: `split_style::{NONE,CXX,DOT_STYLE}` and the `split_name` function prototype.
- Dependencies: explicitly includes `<string_view>` but not `<vector>`, while the API returns `std::vector<std::string_view>`.
- Integration role: small shared interface for language-aware symbol name decomposition.
- Risks: header appears to rely on transitive inclusion of `<vector>`, which is brittle for standalone inclusion.
- Study notes: `DOT_STYLE` is named to avoid a historical Bison/macOS issue; that comment explains the slightly awkward enum name.

## `sources/binutils-gdb/gdb/stack.c`
- Purpose: main implementation of stack-frame printing, selection, traversal, backtrace generation, frame-apply commands, local/argument inspection, and forced-return handling.
- Important symbols: global print-setting tables and `user_frame_print_options`; `last_displayed_symtab_info_type` caches the last shown SAL; core printing flows through `print_stack_frame`, `print_frame_info`, and `do_print_frame_info`; argument/local inspection uses `read_frame_arg`, `print_frame_args`, `print_frame_local_vars`; command families are generated by `frame_command_helper`; bulk operations live in `backtrace_command_1` and `frame_apply_command_count`; `return_command` forces unwinding and optionally writes a return value back through `gdbarch_return_value_as_value`.
- Dependencies: very broad CLI/frame/symtab/value/disassembly/extension infrastructure, plus option parsing (`gdb::option`) and UI abstraction (`ui_out`).
- Integration role: this is the user-facing stack command layer for `frame`, `select-frame`, `info frame`, `backtrace`, `info locals`, `info args`, `up/down`, `return`, and `frame apply`.
- Risks: many paths intentionally swallow `gdb_exception_error` to keep UI output resilient, which can hide underlying issues. Logic depends on mutable global UI/print state, selected-frame restoration, and target-specific frame hooks, so behavior is sensitive to architecture backends.
- Study notes: separate it mentally into four subsystems: print settings/caching, frame rendering, frame selection/navigation, and command registration. `return_command` is the highest-risk behavior because it mutates inferior control flow and register state.

## `sources/binutils-gdb/gdb/stack.h`
- Purpose: public declarations for stack-printing helpers, local/arg iteration utilities, and last-displayed-SAL accessors.
- Important symbols: `find_frame_funname`, `iterate_over_block_arg_vars`, `iterate_over_block_local_vars`, `get_user_print_what_frame_info`, `frame_show_address`, `get_last_displayed_*`, and `frame_apply_all_cmd_completer`.
- Dependencies: relies on many GDB types (`frame_info_ptr`, `symbol`, `block`, `symtab_and_line`, `print_what`, `completion_tracker`) being available from prior includes.
- Integration role: thin interface layer consumed by other debugger subsystems that need frame naming, local iteration, or the “last displayed source location” cache.
- Risks: like several GDB headers, it is declaration-only and not self-contained; standalone inclusion would require a wider include context.
- Study notes: most functions are wrappers around state maintained in `stack.c`; the header is useful mainly to locate extension points rather than to understand behavior.

## `sources/binutils-gdb/gdb/stap-probe.c`
- Purpose: SystemTap static probe support for GDB, including probe discovery from ELF SDT notes, lazy parsing of probe arguments, argument evaluation/agent-expression compilation, semaphore manipulation, and `info probes stap`.
- Important symbols: `stap_static_probe_ops` implements the `static_probe_ops` interface; `stap_probe` stores provider/name/address/semaphore/argument state; `parse_arguments` and the `stap_parse_argument_*` helpers build GDB expression trees for probe operands; `handle_stap_probe` decodes ELF note payloads; `stap_modify_semaphore` updates semaphore counters; `stap_maker_map` binds opcodes to expression node factories.
- Dependencies: probe framework, expression builder/operations, ELF/BFD note data, architecture hooks (`gdbarch_stap_*`), user register mapping, agent-expression generation, and CLI registration.
- Integration role: bridges ELF SDT metadata and GDB’s generic probe framework so users can list probes, inspect/evaluate arguments, and arm/disarm semaphores.
- Risks: the parser is hand-written and architecture-hook-heavy, so unsupported or slightly unusual operand syntaxes fail hard. `get_arg_by_number` checks `n > m_parsed_args.size()` instead of `>=`, so index `size()` would pass the guard and then index past the vector. Semaphore updates intentionally ignore races with other tooling.
- Study notes: read this as two halves: ELF probe ingestion and operand-expression parsing. The parser builds regular GDB expression trees, not a separate evaluator.

## `sources/binutils-gdb/gdb/stap-probe.h`
- Purpose: small support header for SystemTap argument parsing state.
- Important symbols: `stap_parse_info` bundles the current parse cursor, expression builder (`expr_builder`), original argument string, expected argument type, `gdbarch`, and parenthesis depth.
- Dependencies: `parser-defs.h` plus forward-visible GDB type declarations from the include graph.
- Integration role: shared mutable context passed through the recursive-descent / precedence parser in `stap-probe.c`.
- Risks: fields are mostly raw pointers into caller-owned storage, so parsing assumes the backing strings and type objects remain valid throughout parse/evaluation setup.
- Study notes: this struct is effectively the parser state machine; `inside_paren_p` controls when whitespace is skipped.

## `sources/binutils-gdb/gdb/std-operator.def`
- Purpose: master operator/opcode definition list for GDB expressions, intended for macro expansion by other translation units.
- Important symbols: every `OP(...)` entry defines a standard expression opcode, covering binary, unary, ternary, language-specific, and immediate-operand operators such as `BINOP_ADD`, `OP_VAR_VALUE`, `UNOP_CAST`, `STRUCTOP_PTR`, `OP_FUNCALL`, Ada/Fortran extensions, and more.
- Dependencies: consumed by code that defines `exp_opcode`, expression serialization, parser tables, and evaluators.
- Integration role: single source of truth for the expression opcode universe; ordering and membership here shape parser/evaluator interoperability.
- Risks: this file is pure declarative infrastructure, so reorderings or deletions can ripple widely through expression encoding/decoding logic. Comments document implicit operand layouts that other code must obey exactly.
- Study notes: the comments are part of the ABI between parsers and evaluators; this file is worth reading alongside expression-building code, not in isolation.

## `sources/binutils-gdb/gdb/std-regs.c`
- Purpose: installs fallback built-in user registers `$fp`, `$pc`, `$sp`, and `$ps` when the target does not provide its own aliases.
- Important symbols: `value_of_builtin_frame_fp_reg`, `value_of_builtin_frame_pc_reg`, `value_of_builtin_frame_sp_reg`, `value_of_builtin_frame_ps_reg`, and `INIT_GDB_FILE(frame_reg)`.
- Dependencies: frame APIs, `user-regs.h`, value allocation/helpers, and gdbarch register-number/address conversion hooks.
- Integration role: provides portable debugger-visible convenience registers backed by frame state rather than necessarily raw architectural registers.
- Risks: behavior differs by target: `$fp` and `$pc` may come from raw registers when available, otherwise from frame-derived addresses/PCs; `$sp` and `$ps` error out if the architecture does not expose corresponding regnums.
- Study notes: the `$fp` path preserves an old compatibility hook via `gdbarch_deprecated_fp_regnum`; the comments explain why this is legacy behavior.

## `sources/binutils-gdb/gdb/stub-termcap.c`
- Purpose: minimal no-op termcap compatibility layer for environments without a real termcap/curses implementation.
- Important symbols: stub implementations of `tgetent`, `tgetnum`, `tgetflag`, `tgetstr`, `tputs`, `tgoto`, plus weak globals `PC`, `BC`, and `UP` for readline linkage compatibility.
- Dependencies: none beyond C ABI expectations; uses `extern "C"` to match termcap function names from C code.
- Integration role: link-time fallback so GDB/readline can build on constrained hosts, historically Windows and similar setups.
- Risks: functionality is intentionally absent: most queries return failure/`NULL`, and `tputs` just streams bytes through `outfun`. Code that expects real terminal capability handling will degrade to minimal behavior.
- Study notes: the weak-symbol comment matters: this file exists as much for linker/ABI compatibility as for runtime behavior.
