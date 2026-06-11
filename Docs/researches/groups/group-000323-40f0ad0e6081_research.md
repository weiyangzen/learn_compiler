## `sources/binutils-gdb/gdb/linespec.c`
- Purpose: implements GDB’s linespec pipeline from text/location-spec input to `std::vector<symtab_and_line>`, including lexing, parsing, symbol lookup, canonicalization, multi-match selection, and completion.
- Important symbols:
  `linespec`, `linespec_state`, `linespec_parser`, `collect_info` carry parse/search state; `linespec_token` and `linespec_token_type` define the lexer; `linespec_complete_what` drives completion mode; `decode_line_full`, `decode_line_1`, `parse_linespec`, `convert_linespec_to_sals`, `location_spec_to_sals`, `linespec_complete` are the main entry points.
- Parsing/configuration details: recognizes filenames, functions, labels, line offsets, convenience/history variables, address expressions, Objective-C selectors, Ada operators, and trailing keywords (`if`, `thread`, `task`, `inferior`, `-force-condition`). `DECODE_LINE_FUNFIRSTLINE` and `DECODE_LINE_LIST_MODE` materially change SAL generation. Canonical names are accumulated in `canonical_names` to support filtering and multi-location UX.
- Dependencies/integration: tightly coupled to symbol tables (`symtab`, `block_symbol`, `minimal_symbol`), program spaces/objfiles, language hooks (`language_defn`, C++/ObjC/Ada helpers), completion subsystem, and breakpoint/location APIs via `location_spec`. It is the bridge between CLI/UI location syntax and architecture/debug-info-backed code locations.
- Risks/interesting edge cases: lexer is intentionally permissive and packed with language/path exceptions (`::`, Windows drive letters, `[abi:...]`, templates, `operator<`, commas in signatures), so regressions are easy. `compare_msymbols` appears suspicious: `compare_pspace (a.objfile->pspace (), a.objfile->pspace ())` compares `a` to itself, so sorting by program space for minimal symbols is effectively broken in this snippet. State depends on `current_program_space/current_language`, so context switching must remain correct.
- Study notes: read in flow order `parse_linespec` -> `linespec_parse_basic` -> `find_linespec_symbols`/`find_label_symbols` -> `convert_linespec_to_sals`; then study completion (`linespec_complete`) separately, because it reuses parser state but follows different error-tolerant rules.

## `sources/binutils-gdb/gdb/linespec.h`
- Purpose: public interface for the linespec subsystem: decode APIs, completion APIs, keyword helpers, and result container types.
- Important symbols: `decode_line_flags`, `linespec_sals`, `linespec_result`, `decode_line_1`, `decode_line_full`, `decode_line_with_current_source`, `decode_line_with_last_displayed`, `linespec_complete`, `linespec_complete_function`, `linespec_complete_label`, `linespec_expression_to_pc`.
- Configuration semantics: `DECODE_LINE_FUNFIRSTLINE` requests first executable line within functions; `DECODE_LINE_LIST_MODE` changes `FILE:LINE` handling to favor listing behavior over fully expanded breakpoint placement. `linespec_result::pre_expanded` distinguishes “one logical spec with many locations” from per-location expansion.
- Dependencies/integration: depends on `location.h` types such as `location_spec_up`, `symtab_and_line`, `line_offset`, and completion/language types referenced by function signatures. Consumers include breakpoint, list, and other command paths needing parsed source locations.
- Risks/study notes: semantics are richer than the small surface suggests, especially `decode_line_full` selection/filter behavior and ownership of `canonical`. This header is a good map before diving into `linespec.c`.

## `sources/binutils-gdb/gdb/linux-fork.c`
- Purpose: Linux-native checkpoint/fork management for GDB. It tracks forked inferiors, preserves/restores debugger-visible execution state, and exposes CLI commands like `checkpoint`, `restart`, `delete checkpoint`, `detach checkpoint`, and `info checkpoints`.
- Important symbols:
  `fork_info` stores per-checkpoint process identity, saved registers, saved PC, and file descriptor offsets; `checkpoint_inferior_data` stores per-inferior fork lists and numbering; `fork_save_infrun_state`/`fork_load_infrun_state` serialize runtime state; `linux_fork_context`, `linux_fork_mourn_inferior`, `linux_fork_detach`, `linux_fork_killall` manage lifecycle; `scoped_switch_fork_info` temporarily swaps checkpoint contexts.
- Dependencies/integration: heavily integrated with `linux_nat_target`, ptrace, thread/inferior management, register cache, breakpoint insertion/removal, `/proc/<pid>/fd`, inferior calls (`call_function_by_hand`, `find_function_in_inferior`), and CLI/UI output. It depends on single-threaded checkpoint creation and on native Linux process semantics.
- Behavior/configuration notes: checkpoints are per inferior, IDs may be `Num` or `Inf.Num`, and the first real checkpoint causes the current inferior to be inserted as synthetic checkpoint `0`. File descriptor offsets are restored via inferior `lseek` calls; context switches remove/reinsert breakpoints around register/process swaps.
- Risks: state preservation is partial and Linux-specific. Saving file positions via `/proc/.../fd` plus inferior `lseek` is fragile for unusual FDs or side-effectful descriptors. Context switching is explicitly unsafe from a running checkpoint in some cases. Error handling in destructor-based restoration downgrades failures to warnings/quit flags, which avoids throws but can leave partially restored state.
- Study notes: follow command path `checkpoint_command` -> `add_fork`/`fork_save_infrun_state`, then `restart_command` -> `linux_fork_context`. The RAII helper `scoped_switch_fork_info` is central for temporary cross-checkpoint inferior calls like `waitpid`.

## `sources/binutils-gdb/gdb/linux-fork.h`
- Purpose: exports the small public surface of Linux checkpoint/fork support to the rest of GDB.
- Important symbols: `add_fork`, `find_fork_pid`, `linux_fork_killall`, `linux_fork_mourn_inferior`, `linux_fork_detach`, `forks_exist_p`, `linux_fork_checkpointing_p`.
- Dependencies/integration: forward-declares `fork_info`, `lwp_info`, and `inferior`; callers use this header to interact with checkpoint bookkeeping without seeing implementation details like registry storage or CLI commands.
- Risks/study notes: interface is intentionally narrow; most invariants live only in `linux-fork.c`, so call sites must rely on that module for lifecycle correctness.

## `sources/binutils-gdb/gdb/linux-nat-trad.c`
- Purpose: provides a generic Linux native target implementation that reads/writes registers using traditional ptrace user-area access, one register at a time.
- Important symbols: `linux_nat_trad_target::fetch_register`, `fetch_registers`, `store_register`, `store_registers`. Core helper is virtual `register_u_offset`, supplied by concrete architectures.
- Dependencies/integration: depends on `gdbarch` for register count/names/sizes, endian helpers (`extract_unsigned_integer`, `store_unsigned_integer`), ptrace ABI (`PT_READ_U`, `PT_WRITE_U`, `PTRACE_TYPE_RET`), and `regcache`. It is the architecture-neutral half of a ptrace register backend.
- Behavior details: each register is read/written in `sizeof(PTRACE_TYPE_RET)` chunks from the ptrace “user area”; unsupported registers are supplied as unavailable or skipped via `gdbarch_cannot_fetch_register` / `gdbarch_cannot_store_register`.
- Risks: correctness depends on architecture-specific `register_u_offset` and ptrace layout matching GDB expectations. Chunked transfers plus endian packing are subtle for registers whose size is not a multiple of ptrace word size. Any ptrace failure becomes a hard error.
- Study notes: this file is small; the key design point is that architecture subclasses only need to provide offsets while this class handles transport and packing.

## `sources/binutils-gdb/gdb/linux-nat-trad.h`
- Purpose: declares the abstract base class for Linux native ptrace-register access using the “traditional” user-area model.
- Important symbols: `class linux_nat_trad_target : public linux_nat_target`, public overrides `fetch_registers`/`store_registers`, and protected pure virtual `register_u_offset`.
- Dependencies/integration: ties into the larger Linux native target hierarchy via `linux-nat.h`. Concrete per-architecture targets inherit this class and implement the offset calculation.
- Risks/study notes: the abstraction is intentionally thin. All portability pressure is on `register_u_offset` and on assumptions inherited from `linux-nat-trad.c` about ptrace word access and register layout.
