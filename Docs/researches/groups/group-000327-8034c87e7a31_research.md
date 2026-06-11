## `sources/binutils-gdb/gdb/m32r-linux-nat.c`
- Purpose: native GNU/Linux M32R register access layer for live inferiors; plugs an `m32r_linux_nat_target` into `linux_nat_target`.
- Important symbols: `m32r_linux_nat_target::fetch_registers`, `store_registers`, `supply_gregset`, `fill_gregset`, `fetch_regs`, `store_regs`, `regmap`, `M32R_LINUX_NUM_REGS`.
- Register handling: native mode drops `EVB` by setting register count to `M32R_NUM_REGS - 1`; `PSW` and `CBR` are synthesized from split kernel fields; stack pointer comes from `SPU` vs `SPI` depending on a `psw` bit.
- Dependencies: ptrace (`PTRACE_GETREGS`/`SETREGS`), `regcache`, `linux-nat`, `inf-ptrace`, `m32r-tdep.h`, gregset ABI types.
- Integration role: live-process companion to the M32R target description; `INIT_GDB_FILE` assigns `linux_target` and registers the inferior child target.
- Risks: ptrace buffer is cast through `(int) &regs`, which is ABI-fragile on wider host pointer models; `fill_gregset` intentionally skips synthetic regs (`CBR`, `PSW`, `SPU`, `SPI`), so correctness depends on kernel layout and PSW decoding.
- Study notes: compare `regmap`/special-case logic here with core-file regset logic in `m32r-linux-tdep.c`; SP/PSW translation is the main architecture-specific detail.

## `sources/binutils-gdb/gdb/m32r-linux-tdep.c`
- Purpose: GNU/Linux OSABI layer for M32R, mainly signal-trampoline unwinding and core-file regset mapping.
- Important symbols: `m32r_linux_sigtramp_start`, `m32r_linux_rt_sigtramp_start`, `m32r_linux_pc_in_sigtramp`, `m32r_linux_sigtramp_frame_cache`, `m32r_linux_supply_gregset`, `m32r_linux_collect_gregset`, `m32r_linux_init_abi`.
- Signal handling: detects normal and RT trampolines by matching literal instruction bytes in inferior memory; unwinder reconstructs saved register addresses from Linux `sigcontext`.
- Regset/core support: `m32r_pt_regs_offset` maps Linux `pt_regs` layout to GDB regs; `PSW`/`CBR` and SP are synthesized similarly to native code; exposes only a `.reg` section of fixed size `4 * 28`.
- Dependencies: frame/unwind APIs, `trad-frame`, `linux-tdep`, `solib-svr4-linux`, `glibc-tdep`, `regset`, `m32r-tdep.h`.
- Integration role: `m32r_linux_init_abi` narrows register count for Linux native constraints, installs sigtramp unwinder, SVR4 solib hooks, regset iteration, and TLS resolver support.
- Risks: sigtramp detection is byte-pattern based and depends on readable stack memory; register-offset arrays are hard-coded against kernel headers and must stay aligned with ABI reality.
- Study notes: this file is the Linux-specific ABI overlay on top of generic M32R behavior from `m32r-tdep.c`.

## `sources/binutils-gdb/gdb/m32r-tdep.c`
- Purpose: core M32R architecture support: registers, breakpoint encoding, calling convention, prologue analysis, frame unwinding, and gdbarch initialization.
- Important symbols: `m32r_memory_insert_breakpoint`, `m32r_memory_remove_breakpoint`, `m32r_breakpoint_kind_from_pc`, `m32r_sw_breakpoint_from_kind`, `decode_prologue`, `m32r_skip_prologue`, `m32r_frame_unwind_cache`, `m32r_push_dummy_call`, `m32r_return_value`, `m32r_gdbarch_init`.
- Breakpoints: special handling for M32R little-endian instruction packing in 32-bit fetch units; breakpoint insertion may modify only part of a 32-bit word and preserve/clear the parallel bit.
- Unwinding: prologue scanner infers frame size and saved registers from 16-bit and 32-bit instruction encodings; LR is treated as caller PC when building previous-frame register mapping.
- Calling/return ABI: args start in `r0-r3`; large structs/unions are passed by reference; return values up to 8 bytes come back in `RET1/RET2`.
- Dependencies: `regcache`, frame APIs, disassembly/memory readers, `m32r-tdep.h`, `gdbarch`, `arch-utils`.
- Integration role: establishes the base M32R `gdbarch`, then lets OSABI code override pieces via `gdbarch_init_osabi`.
- Risks: prologue decoding is heuristic and instruction-pattern specific; some comments note uncertainty when no `mv fp, sp` is found; dummy call code increments/decrements `argreg` and sizes in a way worth careful review when debugging ABI issues.
- Study notes: this is the architectural anchor; Linux files mostly adapt its register numbering and unwind model.

## `sources/binutils-gdb/gdb/m32r-tdep.h`
- Purpose: small public interface for M32R target-dependent code.
- Important symbols: `m32r_gdbarch_tdep`, `enum m32r_regnum`, `M32R_NUM_REGS`.
- Configuration: exposes canonical register numbers, including ABI-significant aliases like `ARG1_REGNUM`, `ARGN_REGNUM`, `RET1_REGNUM`.
- Dependencies: only `gdbarch.h`.
- Integration role: shared contract for native/Linux target code and generic M32R gdbarch initialization.
- Risks: Linux native code assumes `M32R_NUM_REGS` includes `EVB`, then subtracts one; any renumbering here would ripple into regmaps elsewhere.
- Study notes: register enum values are referenced directly by hard-coded arrays in both `m32r-linux-nat.c` and `m32r-linux-tdep.c`.

## `sources/binutils-gdb/gdb/m68hc11-tdep.c`
- Purpose: full architecture support for Motorola 68HC11/68HC12, including soft-register modeling, prologue decoding, unwinding, dummy calls, return ABI, register display, and ELF-specific behavior.
- Important symbols: `m68gc11_gdbarch_tdep`, `m68hc11_initialize_register_info`, `m68hc11_pseudo_register_read`, `m68hc11_scan_prologue`, `m68hc11_frame_unwind_cache`, `m68hc11_push_dummy_call`, `m68hc11_return_value`, `m68hc11_elf_make_msymbol_special`, `m68hc11_gdbarch_init`.
- Register model: mixes hard CPU regs with GCC “soft registers” stored in memory and discovered via minimal symbols like `_.frame`, `_.tmp`, `_.dN`; 68HC12 may expose banked PC via `HARD_PAGE_REGNUM`.
- Prologue/unwind logic: table-driven instruction-sequence matcher (`insn_sequence`) recognizes save-frame/local-allocation patterns for both 68HC11 and 68HC12; unwind state depends on return style `RTS`/`RTC`/`RTI`.
- ABI behavior: first arg may go in `D`/`X`; structures and values larger than 4 bytes use struct-return convention; pseudo-PC handling for banked mode synthesizes 32-bit addresses from page + PC.
- Dependencies: `opcode/m68hc11.h`, `elf/m68hc11.h`, `elf-bfd.h`, DWARF unwinder, reggroups, minimal symbols, target memory access.
- Integration role: a single file initializes both `bfd_arch_m68hc11` and `bfd_arch_m68hc12`, selecting behavior from ELF flags and arch kind.
- Risks: `use_page_register` incorrectly returns `tdep->stack_correction` instead of `tdep->use_page_register`, which looks like a visible bug; global soft-register cache is process-wide mutable state; prologue analysis is compiler-pattern dependent.
- Study notes: this file couples symbol-table conventions, ELF flags, and unwind heuristics more tightly than most other targets; the soft-register mechanism is the main distinctive subsystem.

## `sources/binutils-gdb/gdb/m68k-bsd-nat.c`
- Purpose: native NetBSD/OpenBSD-style m68k register access plus BSD kernel-VM PCB reconstruction.
- Important symbols: `m68k_bsd_nat_target`, `m68kbsd_supply_gregset`, `m68kbsd_supply_fpregset`, `m68kbsd_collect_gregset`, `m68kbsd_collect_fpregset`, `m68kbsd_supply_pcb`.
- Register handling: live inferior access uses `PT_GETREGS`/`SETREGS` and `PT_GETFPREGS`/`SETFPREGS`; FP offsets are delegated to `m68kbsd_fpreg_offset`.
- Kernel-VM support: `m68kbsd_supply_pcb` reconstructs callee-saved register state from `struct pcb`, then reads saved PC from the frame pointer chain.
- Dependencies: BSD ptrace headers, `<machine/reg.h>`, `<machine/pcb.h>`, `netbsd-nat.h`, `bsd-kvm.h`, `m68k-tdep.h`.
- Integration role: registers the native target and adds BSD KVM target support in `INIT_GDB_FILE`.
- Risks: PCB interpretation is explicitly based on a specific NetBSD layout comment; FP/SP PCB indices are conditionally defined for portability, so header mismatches would be dangerous.
- Study notes: this file is a thin native shim; most architecture knowledge stays in `m68k-tdep.c` and `m68k-bsd-tdep.c`.

## `sources/binutils-gdb/gdb/m68k-bsd-tdep.c`
- Purpose: BSD-specific m68k ABI layer, focused on core-file register sections and OSABI setup.
- Important symbols: `m68kbsd_fpreg_offset`, `m68kbsd_supply_gregset`, `m68kbsd_supply_fpregset`, `m68kbsd_iterate_over_regset_sections`, `m68kbsd_init_abi`.
- Core support: describes `.reg` and `.reg2` note layouts using fixed sizes for BSD `struct reg` and `struct fpreg`; general-reg reader can cascade into FP data if both are concatenated.
- ABI configuration: sets jump-buffer metadata (`jb_pc`, `jb_elt_size`), breakpoint PC decrement, SVR4 ABI semantics, NetBSD-specific struct return mode, and SVR4 shared-library ops.
- Dependencies: `m68k-tdep.h`, `regset`, `solib-svr4`, `osabi`, `regcache`.
- Integration role: `gdbarch_register_osabi` wires this as the NetBSD handler for m68k ELF.
- Risks: `m68kbsd_supply_fpregset` loops to `M68K_PC_REGNUM`, which appears broader than pure FP/control register range and is worth scrutiny; core note sizes are ABI-fixed and header-dependent.
- Study notes: pair this with `m68k-bsd-nat.c` to see the same register layouts used for live and core debugging.

## `sources/binutils-gdb/gdb/m68k-linux-nat.c`
- Purpose: native GNU/Linux m68k live-register support, with ptrace fallback paths and TLS thread-area hook for `libthread_db`.
- Important symbols: `m68k_linux_nat_target`, `regmap`, `fetch_register`, `store_register`, `old_fetch_inferior_registers`, `supply_gregset`, `fill_gregset`, `supply_fpregset`, `fill_fpregset`, `ps_get_thread_area`.
- Register access: prefers `PTRACE_GETREGS/SETREGS` and `GETFPREGS/SETFPREGS`, but can fall back to peeking/poking `struct user` slots one register at a time if `GETREGS` is unsupported.
- ABI details: `regmap` aligns GDB regs with Linux ptrace slots; FP registers are 12-byte 68881-style values plus 3 FP control words.
- Dependencies: `linux-nat`, `gregset.h`, `gdb_proc_service.h`, `m68k-tdep.h`, `inf-ptrace`, Linux ptrace/user/procfs headers.
- Integration role: supplies the live-process half of Linux m68k debugging and exports `ps_get_thread_area` for thread-local storage support.
- Risks: ptrace buffers are again passed as `(int)&regs`; fallback support depends on `struct user` slot numbering; runtime toggling of `have_ptrace_getregs` changes behavior after an `EIO`.
- Study notes: compare live register conversions here with core/unwind logic in `m68k-linux-tdep.c`; both must agree on register ordering.

## `sources/binutils-gdb/gdb/m68k-linux-tdep.c`
- Purpose: GNU/Linux OSABI layer for m68k, handling sigtramp unwinding, Linux core regsets, shared-library/TLS hooks, and uClinux differentiation.
- Important symbols: `m68k_linux_pc_in_sigtramp`, `m68k_linux_get_sigtramp_info`, `m68k_linux_sigtramp_frame_cache`, `m68k_linux_gregmap`, `m68k_linux_fpregmap`, `m68k_linux_iterate_over_regset_sections`, `m68k_linux_init_abi`, `target_is_uclinux`.
- Signal support: detects normal vs RT trampolines from opcode windows around PC; chooses among three saved-register layouts: classic Linux sigcontext, uClinux sigcontext, or RT `ucontext`.
- Core support: regsets are expressed with `regcache_map_entry` tables; `.reg` includes an explicit skip for `orig_d0`; `.reg2` covers 8 FP regs plus 3 control regs.
- Dependencies: `linux-tdep`, `glibc-tdep`, `solib-svr4-linux`, `observable`, `auxv`, `regset`, `trad-frame`, `m68k-tdep.h`.
- Integration role: extends base m68k architecture with Linux calling/return rules, sigtramp unwinder, shared-library resolver skipping, regset iteration, and TLS module-address fetch.
- Risks: sigtramp detection is raw-instruction matching; `target_is_uclinux` is global cached state reset only on inferior creation; frame ID comment notes known long-standing inaccuracy for trampoline start PC.
- Study notes: the uClinux split is the key Linux-specific wrinkle; this file is a good example of OSABI code layering on a reusable architecture core.

## `sources/binutils-gdb/gdb/m68k-tdep.c`
- Purpose: main Motorola 68000-family architecture implementation for GDB: register typing, value conversion, calling/return conventions, prologue analysis, unwinding, dummy calls, longjmp support, target-description validation, and OSABI sniffing.
- Important symbols: `m68k_register_type`, `m68k_convert_register_p`, `m68k_register_to_value`, `m68k_return_value`, `m68k_svr4_return_value`, `m68k_push_dummy_call`, `m68k_analyze_prologue`, `m68k_frame_cache`, `m68k_get_longjmp_target`, `m68k_svr4_init_abi`, `m68k_gdbarch_init`.
- Register/value model: can represent 68881 extended FP registers or hide FP regs entirely; converts floating register formats on read/write; status register gets a custom flags type.
- ABI behavior: supports default GCC-style, SVR4, GNU/Linux-like, and embedded pointer-return variants through `m68k_gdbarch_tdep`; aggregate return policy is size/alignment sensitive.
- Unwinding: prologue analysis understands several stack-frame setup forms plus register-save patterns (`movem`, `fmovem`, `link`, `subq`, `lea`); frame cache reconstructs saved regs and caller SP.
- Architecture selection: inspects target descriptions and ELF attributes to choose flavour (`plain`, `coldfire`, `fido`), FP presence, and float return convention.
- Dependencies: DWARF unwinder, target descriptions, ELF attributes, float conversion helpers, `m68k-tdep.h`.
- Integration role: foundational m68k gdbarch used by BSD/Linux OSABI layers; OSABI overrides are applied after generic setup.
- Risks: prologue analysis is pattern based and can fail on unfamiliar compiler output; `m68k_get_longjmp_target` contains a suspicious comma-expression in the second `target_read_memory` condition; return-value logic is subtle and ABI-sensitive.
- Study notes: this is the architectural control center for all m68k variants in this manifest.

## `sources/binutils-gdb/gdb/m68k-tdep.h`
- Purpose: shared declarations for m68k target-dependent code.
- Important symbols: `enum m68k_regnum`, `M68K_NUM_REGS`, `M68K_MAX_REGISTER_SIZE`, `enum struct_return`, `enum m68k_flavour`, `struct m68k_gdbarch_tdep`, `m68k_svr4_init_abi`, `m68kbsd_fpreg_offset`.
- Configuration: `m68k_gdbarch_tdep` stores jump-buffer metadata, struct/pointer return registers, float-return mode, flavour, FP presence, and cached register types.
- Dependencies: `gdbarch.h`.
- Integration role: contract shared by generic core, BSD/Linux OSABI files, and native register-access code.
- Risks: many behaviors are indirect through `m68k_gdbarch_tdep`; inconsistencies between stored ABI knobs and caller expectations would be hard to debug.
- Study notes: reading this first helps decode how `m68k-tdep.c` parameterizes per-ABI behavior.

## `sources/binutils-gdb/gdb/machoread.c`
- Purpose: Mach-O symbol reader for GDB, including minimal-symbol population, OSO companion object processing, DSYM lookup, and relocation support for debug sections.
- Important symbols: `oso_el`, `macho_symtab_add_minsym`, `macho_symtab_read`, `macho_add_oso_symfile`, `macho_symfile_read_all_oso`, `macho_check_dsym`, `macho_symfile_read`, `macho_symfile_relocate`, `macho_symfile_offsets`.
- Symbol ingestion: scans main executable symbol table, emits minimal symbols for non-debugging entries, and tracks `N_OSO` ranges for deferred debug loading.
- OSO/DSYM handling: can sort/group archive-member OSOs, open archives, rebase OSO sections by matching symbols against the main executable, and prefer a UUID-matched `.dSYM` bundle when present.
- Dependencies: BFD Mach-O APIs, DWARF initialization/frame building, GDB objfile/symfile infrastructure, minimal symbol reader, complaints/warnings.
- Integration role: registered as the `sym_fns` handler for Mach-O BFD flavour; also installs `set/show debug mach-o`.
- Risks: large amount of hard-coded Mach-O stab-state logic; section rebasing depends on name matching and symbol correspondence; stabs-only OSO support is explicitly unimplemented.
- Study notes: the interesting design point is split debug ingestion: main executable first, then OSO or DSYM side files.

## `sources/binutils-gdb/gdb/macrocmd.c`
- Purpose: CLI frontend for macro inspection and user-defined macro management.
- Important symbols: `macro_expand_command`, `macro_expand_once_command`, `info_macro_command`, `info_macros_command`, `macro_define_command`, `macro_undef_command`, `macro_list_command`, `print_macro_definition`, `show_pp_source_pos`.
- Command set: adds `macro` prefix commands plus `info macro` and `info macros`; supports expansion, one-step expansion request, definition lookup, defining/undefining user macros, and listing user macros.
- Scope handling: all read-only commands resolve a `macro_scope` via `default_macro_scope` or `sal_macro_scope`, then query macro tables through `macroscope`/`macrotab`.
- Dependencies: macro parser/expander (`macroexp.h`), macro table APIs, source-location decoding, CLI command registration, styled output.
- Integration role: user-visible interface layer above the macro engine and scope resolver.
- Risks: `macro expand-once` is exposed here but backend support is unimplemented in `macroexp.c`; option parsing for `info macro` is manual and intentionally permissive with `--`.
- Study notes: this file is thin; most behavior lives in `macroexp.c` and `macroscope.c`.

## `sources/binutils-gdb/gdb/macroexp.c`
- Purpose: implementation of C/C++ preprocessor-style macro tokenization, substitution, stringification, splicing protection, and recursive expansion.
- Important symbols: `shared_macro_buffer`, `growable_macro_buffer`, `get_token` and token-class helpers, `append_tokens_without_splicing`, `stringify`, `gather_arguments`, `substitute_args`, `expand`, `maybe_expand`, `scan`, `macro_expand`, `macro_expand_next`.
- Tokenization: recognizes comments, identifiers, pp-numbers, character/string literals, and punctuators using standalone scanners; token buffers track `last_token` and identifier status.
- Expansion engine: supports object-like and function-like macros, variadic macros, GNU comma-elision around `## __VA_ARGS__`, and `__VA_OPT__`; recursively rescans replacement lists while preventing immediate re-expansion loops via `macro_name_list`.
- Output safety: `append_tokens_without_splicing` reparses concatenation boundaries and inserts spaces when needed to avoid accidental token merging.
- Dependencies: `macrotab`, `macroscope`, `c-lang.h` escape parsing, GDB allocation helpers.
- Integration role: backend used by CLI macro commands and by parser-oriented `macro_expand_next`.
- Risks: `macro_expand_once` is stubbed with an error despite public declaration and CLI exposure; behavior is intentionally C-preprocessor-like but hand-rolled, so edge-case compatibility depends on these scanners.
- Study notes: the most important control flow is `scan -> maybe_expand -> expand -> substitute_args -> scan`; token-splice avoidance is a distinctive implementation detail.

## `sources/binutils-gdb/gdb/macroexp.h`
- Purpose: public interface for macro expansion utilities.
- Important symbols: `macro_expand`, `macro_expand_once`, `macro_expand_next`, `macro_is_whitespace`, `macro_is_identifier_nondigit`, `macro_is_digit`, `macro_stringify`.
- Dependencies: relies on `macro_scope` and GDB smart-pointer utilities.
- Integration role: shared API between CLI command code and any parser/evaluator needing macro expansion.
- Risks: header promises `macro_expand_once`, but implementation currently raises an error.
- Study notes: `macro_expand_next` exists specifically for token-by-token parser integration, not just CLI display.

## `sources/binutils-gdb/gdb/macroscope.c`
- Purpose: resolves which macro table and source line are in scope for a query, and maintains the user-defined macro table.
- Important symbols: `macro_user_macros`, `sal_macro_scope`, `user_macro_scope`, `default_macro_scope`, `standard_macro_lookup`.
- Scope resolution: maps a `symtab_and_line` to a `macro_scope` by locating the included source file within a compilation unit’s macro table; falls back to the compilation unit main file or user macro scope when needed.
- User macros: `INIT_GDB_FILE` allocates a mutable macro table named `"<user-defined>"` and enables redefinitions.
- Dependencies: macro table/source APIs, symtab/source/frame state, current inferior/program-space access, complaint reporting.
- Integration role: central policy layer used by command handlers and expansion logic to decide visibility and precedence; user-defined macros override file-sourced macros.
- Risks: fallback when the symtab file is absent from macro info is heuristic and complaint-based, not exact; scope depends on selected frame or current source position.
- Study notes: this file explains why macro commands can still work without a valid frame by falling back to current listing position or user macros.

## `sources/binutils-gdb/gdb/macroscope.h`
- Purpose: declarations for macro-scope resolution and user macro table access.
- Important symbols: `macro_user_macros`, `struct macro_scope`, `sal_macro_scope`, `user_macro_scope`, `default_macro_scope`, `standard_macro_lookup`.
- Configuration: `macro_scope` is minimal: a `macro_source_file *` plus a line number and `is_valid()` helper.
- Dependencies: `macrotab.h`, `symtab.h`.
- Integration role: shared contract between macro commands, macro expander, and scope resolver implementation.
- Risks: a valid scope requires a non-null `file`; callers must handle invalid scope explicitly.
- Study notes: small but important API boundary for the macro subsystem.
