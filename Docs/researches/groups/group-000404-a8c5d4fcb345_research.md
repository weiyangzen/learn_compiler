## `sources/binutils-gdb/gdb/xtensa-linux-nat.c`
- Purpose: Xtensa GNU/Linux native target for GDB. It subclasses `linux_nat_target` and implements register fetch/store over `ptrace`, including Xtensa-specific extended registers.
- Important symbols: `xtensa_linux_nat_target::{fetch_registers,store_registers}`, `fill_gregset`, `supply_gregset_reg`, `fetch_gregs`/`store_gregs`, `fetch_xtregs`/`store_xtregs`, `ps_get_thread_area`, and init-time `xtreg_lo`/`xtreg_high` range calculation.
- Dependencies: GDB regcache/gdbarch APIs, Linux native target plumbing, `PTRACE_GETREGS`/`SETREGS`, Xtensa-only `PTRACE_GETXTREGS`/`SETXTREGS`, `xtensa_elf_gregset_t` from `gregset.h`, and the compiled-in table from `xtensa-xtregs.c`.
- Integration role: bridges kernel register layouts to GDB cooked/raw register numbers; Linux thread-db TLS lookup uses `ps_get_thread_area` and `threadptr`.
- Risks: FP regset hooks are stubbed out; extended-reg support is table-driven but hardcoded; `a0..a15` alias mapping depends on `windowbase` math being correct; failures are surfaced only through `perror_with_name`.

## `sources/binutils-gdb/gdb/xtensa-linux-tdep.c`
- Purpose: Linux OSABI layer for Xtensa. It adjusts signal-number translation and finalizes Linux-specific `gdbarch` behavior.
- Important symbols: `xtensa_linux_gdb_signal_from_target`, `xtensa_linux_gdb_signal_to_target`, `xtensa_linux_init_abi`, and `gdbarch_register_osabi` in `INIT_GDB_FILE`.
- Dependencies: generic Linux tdep helpers, SVR4 solib support, Xtensa tdep state from `xtensa_gdbarch_tdep`.
- Integration role: trims privileged registers out of the native-visible register file by converting them into pseudo regs, installs Linux ILP32 shared-library ops, and enables TLS lookup with `svr4_fetch_objfile_link_map`.
- Risks: signal mapping is explicitly limited to realtime 32..63; `GDB_SIGNAL_REALTIME_64` is rejected; behavior assumes Xtensa Linux ABI details match current kernel numbering.

## `sources/binutils-gdb/gdb/xtensa-tdep.c`
- Purpose: main Xtensa architecture backend for GDB. It defines register typing/naming, pseudo-register semantics, frame unwinding for both windowed and Call0 ABIs, return-value rules, dummy calls, breakpoints, prologue skipping, and core-file regset support.
- Important symbols: register helpers `windowing_enabled`, `arreg_number`, `areg_number`; pseudo-register paths `xtensa_pseudo_register_read`/`write`; masked-register assembly helpers `xtensa_register_read_masked`/`write_masked`; frame machinery `xtensa_frame_cache`, `call0_analyze_prologue`, `call0_frame_cache`, `xtensa_window_interrupt_frame_cache`; ABI hooks `xtensa_return_value`, `xtensa_push_dummy_call`, `xtensa_skip_prologue`; arch init `xtensa_gdbarch_init`.
- Dependencies: GDB frame/unwind/dwarf2/gdbarch subsystems, Xtensa ISA decode library (`xtensa-isa.h`), generated Xtensa config/register map, SVR4 solib ops, and ELF gregset definitions.
- Integration role: this is the central Xtensa port. Linux-specific files layer on top of it, while native/core-file paths reuse its register numbering and unwind logic.
- Risks: much of the unwind logic is heuristic and instruction-decoder-driven; windowed interrupt handling simulates target code and mutates live registers during analysis; several behaviors depend on compile-time Xtensa config macros and hardcoded special-register numbers; unsupported or unusual prologues fall back to warnings and partial backtraces.
- Study notes: this file effectively contains two unwind engines, one for Call0 and one for windowed ABI. The duplication of gregset mapping here and in `xtensa-linux-nat.c` is intentional but worth comparing when tracing register bugs.

## `sources/binutils-gdb/gdb/xtensa-tdep.h`
- Purpose: Xtensa tdep data model. It defines register kinds/groups/flags, register descriptors, call ABI enums, and the `xtensa_gdbarch_tdep` structure carried by `gdbarch`.
- Important symbols: `xtensa_register_type_t`, `xtensa_register_group_t`, `xtensa_target_flags_t`, `xtensa_mask_t`, `xtensa_register_t`, `XTREG`/`XTREG_END` macros, `call_abi_t`, `ctype_cache`, and `xtensa_gdbarch_tdep`.
- Dependencies: `arch/xtensa.h`, `gdbarch.h`, and many `xtensa-config.h` macros (`XCHAL_*`, `XSHAL_*`) that seed defaults.
- Integration role: shared contract between generated Xtensa register/config data and runtime code in `xtensa-tdep.c`/`xtensa-linux-*`.
- Risks: field defaults are tightly coupled to generated config headers and register numbering conventions; `XTENSA_TDEP_VERSION` must track incompatible struct/config changes; group-bit construction in `XTREG` is macro-heavy and non-obvious.

## `sources/binutils-gdb/gdb/xtensa-xtregs.c`
- Purpose: table mapping Linux Xtensa extended-register ptrace layout to GDB register numbers.
- Important symbols: `xtensa_regtable_t`, `XTENSA_ELF_XTREG_SIZE`, and `xtensa_regmap_table` with one visible entry for `scompare1`.
- Dependencies: included directly as source by `xtensa-linux-nat.c`, not as a header.
- Integration role: drives `fetch_xtregs`/`store_xtregs` and the `xtreg_lo`/`xtreg_high` range detection.
- Risks: currently tiny and fully hardcoded; `XTENSA_ELF_XTREG_SIZE` is `4`, so any broader xtregset would require table and size expansion.

## `sources/binutils-gdb/gdb/yy-remap.h`
- Purpose: preprocessor-based renaming of yacc global symbols so multiple generated parsers can coexist in one GDB binary.
- Important symbols: `GDB_YY_REMAP_PREFIX`, token-pasting macros `GDB_YY_REMAP_{1,2}`, and remaps for `yyparse`, `yylex`, `yyerror`, tables, stacks, and debug arrays.
- Dependencies: callers must define `GDB_YY_REMAP_PREFIX` before inclusion; assumes traditional yacc/Bison global symbol set.
- Integration role: link-time namespace isolation for parser objects.
- Risks: only remaps the known yacc-era globals; newer parser generators adding different exported names can still collide.

## `sources/binutils-gdb/gdb/z80-tdep.c`
- Purpose: Z80/eZ80 target backend. It sets register metadata, SDCC-oriented prologue analysis, frame unwinding, return-value conventions, software single-step, breakpoint encoding, overlay-table support, and instruction classification.
- Important symbols: `z80_gdbarch_tdep`, `z80_scan_prologue`, `z80_frame_unwind_cache`, `z80_skip_prologue`, `z80_return_value`, `z80_breakpoint_kind_from_pc`, `z80_software_single_step`, overlay helpers `z80_read_overlay_region_table`/`z80_overlay_update`, opcode tables, and `z80_get_insn_info`.
- Dependencies: GDB frame/arch APIs, target descriptions from `features/z80.c`, minimal symbols such as `__sdcc_enter_ix`, `_break_handler`, `_novly_regions`, `_ovly_region_table`, and target memory reads.
- Integration role: architecture-specific runtime for classic Z80 and eZ80 variants, including ADL-mode address sizing and disassembly-driven control-flow reasoning.
- Risks: prologue recognition is heuristic and tuned to specific compiler idioms; single-step logic has an explicit TODO for MADL; static caches like breakpoint handler address and overlay tables are process-global; breakpoint fallback to `CALL` is noted as dangerous.
- Study notes: the instruction tables plus `z80_get_insn_info` form a compact prefix decoder reused by stepping, unwind heuristics, and `insn_is_*` predicates.

## `sources/binutils-gdb/gdb/z80-tdep.h`
- Purpose: declares Z80 register numbering and packed-register sizes used by stubs and the tdep backend.
- Important symbols: `enum z80_regnum`, `Z80_NUM_REGS`, `Z80_REG_BYTES`, `EZ80_NUM_REGS`, `EZ80_REG_BYTES`.
- Dependencies: consumed by `z80-tdep.c` and any Z80 stub/tdesc code expecting this register order.
- Integration role: stable numbering contract across the Z80 port.
- Risks: assumes fixed register ordering and pair widths; eZ80 extension is appended, so mismatched target descriptions would break register mapping.

## `sources/binutils-gdb/gdbserver/Makefile.in`
- Purpose: template makefile for building `gdbserver`, `gdbreplay`, and optional in-process agent (`libinproctrace.so`).
- Important symbols/configuration: `COMPILE`, `INTERNAL_CFLAGS`, `INTERNAL_LDFLAGS`, `SFILES`, `OBS`, `GDBREPLAY_OBS`, `IPA_OBJS`, `XML_FILES`/`XML_BUILTIN`, dependency-mode overrides, and pattern rules compiling C sources as C++ with `-x c++`.
- Dependencies: generated `config.h`, gnulib, `libiberty`, `libgdbsupport`, XML feature scripts, regformat generation scripts, pthread flags, and configure-substituted tool variables.
- Integration role: central build recipe for gdbserver artifacts, including generated version/XML/regformat sources and install/uninstall targets.
- Risks: logic is sensitive to GNU make behavior and dependency-mode rewrites; IPA build intentionally undoes some gnulib replacements; mixed-language compilation can hide C/C++ portability issues; source lists are expected to stay alphabetically sorted.

## `sources/binutils-gdb/gdbserver/acinclude.m4`
- Purpose: local autoconf macro includes plus one gdbserver-specific probe macro.
- Important symbols: chained `m4_include` lines for BFD/GDBsupport/config macros and `GDBSERVER_HAVE_THREAD_DB_TYPE`, which compile-tests for a type in `<thread_db.h>` and emits `HAVE_<TYPE>`.
- Dependencies: external `.m4` files from sibling directories and autoconf cache/compile-test machinery.
- Integration role: feeds `aclocal`/`configure` generation with project-specific macros not otherwise discovered cleanly.
- Risks: type-detection macro depends on header parseability only, not runtime correctness; editing included macro sets can easily desynchronize configure regeneration.

## `sources/binutils-gdb/gdbserver/aclocal.m4`
- Purpose: generated macro bundle produced by `aclocal 1.15.1` for gdbserver configure generation.
- Important symbols: standard automake helper macros (`AM_AUX_DIR_EXPAND`, `AM_CONDITIONAL`, `AM_PROG_INSTALL_SH`, `AM_MAINTAINER_MODE`, `AM_PROG_INSTALL_STRIP`) plus `m4_include([acinclude.m4])` and other config includes.
- Dependencies: automake/autoconf toolchain and all included `.m4` fragments.
- Integration role: generated input to `autoconf`; effectively the flattened macro namespace used by configure scripts.
- Risks: this is generated source, so manual edits are fragile and likely overwritten; version skew with installed autotools can change emitted macro behavior.

## `sources/binutils-gdb/gdbserver/ax-result-types.def`
- Purpose: X-macro list of agent-expression evaluation result codes and user-visible string descriptions.
- Important symbols: `AX_RESULT_TYPE(expr_eval_..., "terror:...")` entries such as `expr_eval_no_error`, `expr_eval_stack_overflow`, `expr_eval_invalid_memory_access`.
- Dependencies: included by `ax.h` for enum generation; likely also reused elsewhere for string tables.
- Integration role: single source of truth for error/result taxonomy in agent-expression evaluation.
- Risks: ordering and names are ABI-like for any generated enums/string mappings; adding/removing entries affects all includers.

## `sources/binutils-gdb/gdbserver/ax.cc`
- Purpose: implements gdbserver agent-expression parsing, optional bytecode-to-native compilation, native-emit glue, a format-string-safe-ish `printf` helper, and the bytecode interpreter used for tracepoints/agent evaluation.
- Important symbols: `gdb_agent_op` enum and names from `gdbsupport/ax.def`; packet helpers `gdb_parse_agent_expr`, `gdb_free_agent_expr`, `gdb_unparse_agent_expr`; compiler path `compile_bytecodes`, `bytecode_address_table`, peephole goto-combine logic; interpreter `gdb_eval_agent_expr`; helper `ax_printf`.
- Dependencies: `ax.h`, tracepoint/TSV helpers, `gdbsupport/rsp-low.h`, target-specific `emit_ops`, register collection helpers, inferior-memory access functions, and `format_pieces`.
- Integration role: core execution engine for agent expressions in gdbserver and the in-process agent, both interpreted and target-JIT-like compiled forms.
- Risks: `ax_vdebug` uses `vsprintf` into a fixed 1 KB buffer; compiler handles only a subset of opcodes and returns `expr_eval_unhandled_opcode` for many valid ones; evaluator uses a fixed `STACK_MAX` 100 and relies on bytecode correctness for `pc` bounds; malformed `printf` bytecode can hard-error.
- Study notes: there are two execution models in one file. The non-`IN_PROCESS_AGENT` section is a target-emitter frontend; `gdb_eval_agent_expr` is the portable interpreter and the best place to understand bytecode semantics first.

## `sources/binutils-gdb/gdbserver/ax.h`
- Purpose: declarations and shared data structures for agent expressions.
- Important symbols: `enum eval_result_type` generated from `ax-result-types.def`; `struct agent_expr`; `struct eval_agent_expr_context`; function declarations for parse/free/unparse/compile/eval; `struct emit_ops` target callback vtable.
- Dependencies: `regcache.h`, and under `IN_PROCESS_AGENT` the agent support header plus `debug_threads` remapping.
- Integration role: interface between bytecode consumers, interpreter/compiler code, and target-specific native emitters.
- Risks: `emit_ops` is broad and partly optional, so targets can fail late at compile time; `emit_call` is declared here but not used in the visible compiler path, suggesting legacy or target-specific surface area.

## `sources/binutils-gdb/gdbserver/config.in`
- Purpose: autoheader-generated feature template for gdbserver’s `config.h`.
- Important symbols/configuration: compile-time feature probes for headers/functions/types (`HAVE_*`), ptrace argument typedef macros, thread-db toggles, XML/threading/win32 switches, large-file defines, and package metadata placeholders.
- Dependencies: values are filled by `configure`; this file itself is not final configuration.
- Integration role: central conditional-compilation contract for gdbserver and related shared sources.
- Risks: generated template should not be edited manually; many code paths depend on exact probe results, especially ptrace/thread_db/register-set feature macros.
