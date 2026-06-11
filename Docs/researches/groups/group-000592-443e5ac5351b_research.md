## `sources/binutils-gdb/readline/readline/terminal.c`
- Purpose: terminal/termcap integration for Readline; discovers screen size, loads terminal capability strings, binds arrow-key escape sequences, and emits control sequences for cursor, bell, standout, region color, meta key, and keypad control.
- Important symbols/config: `rl_prefer_env_winsize`, `rl_change_environment`, `_rl_screenwidth/_rl_screenheight/_rl_screenchars`, `_rl_term_autowrap`, `_rl_enable_keypad`, `_rl_enable_meta`, the `_rl_term_*` capability globals, and `tc_strings[]` as the capability lookup table.
- Dependencies/integration: termcap APIs (`tgetent`, `tgetstr`, `tgetnum`, `tgetflag`, `tputs`), tty size APIs (`ioctl(TIOCGWINSZ)` plus OS-specific fallbacks), shell env helpers (`sh_get_env_value`, `sh_set_lines_and_columns`), and keymaps from emacs/vi mode. `rl_resize_terminal` and `rl_reset_terminal` feed redisplay and SIGWINCH handling.
- Risks/study notes: global mutable terminal state is platform-heavy and non-reentrant; `_rl_term_autowrap == 0` decrements effective width, which affects line math; “dumb” or failed termcap init falls back to partial behavior; study `_rl_get_screen_size`, `_rl_init_terminal_io`, and `bind_termcap_arrow_keys` together.

## `sources/binutils-gdb/readline/readline/text.c`
- Purpose: core line-editing engine for insertion, deletion, movement, case changes, transposition, char search, and mark/region state over `rl_line_buffer`.
- Important symbols/config: `rl_insert_text`, `rl_delete_text`, `_rl_replace_text`, `rl_replace_line`, `_rl_insert_char`, `_rl_overwrite_char`, `rl_insert`, movement commands, `pending_bytes`/`mbstate_t` for multibyte assembly, `TEXT_COUNT_MAX`, and static `mark_active`.
- Dependencies/integration: relies on global editor state (`rl_point`, `rl_end`, `rl_line_buffer`), undo support (`rl_add_undo`, undo groups), multibyte helpers from `rlmbutil.h`, redisplay/terminal helpers, and callback-mode plumbing for quoted insert and char search.
- Risks: many boundary-sensitive paths; `_rl_replace_text` passes `end + 1` into `rl_delete_text`, so callers must understand its inclusive end convention; multibyte pending-state handling plus `stored_count` is subtle; `rl_insert` may consume extra typeahead and then re-dispatch via `rl_execute_next`.
- Study notes: distinguish byte-oriented vs character-oriented movement APIs, and track how edit commands preserve undoability and mark correctness via `_rl_fix_point`/`_rl_fix_mark`.

## `sources/binutils-gdb/readline/readline/tilde.c`
- Purpose: standalone tilde expansion implementation for `~`, `~/...`, and `~user/...`, with hooks for custom expansion syntax.
- Important symbols/config: hook globals `tilde_expansion_preexpansion_hook` and `tilde_expansion_failure_hook`, configurable `tilde_additional_prefixes/suffixes`, and helpers `tilde_find_prefix`, `tilde_find_suffix`, `isolate_tilde_prefix`, `glue_prefix_and_suffix`.
- Dependencies/integration: uses shell helpers `sh_get_env_value` and `sh_get_home_dir`, passwd lookups (`getpwnam`, `endpwent`), and `xmalloc`/`xrealloc`. `tilde_expand_word` is the primitive; `tilde_expand` scans whole strings and expands each tilde word.
- Risks: global hooks/config arrays are process-wide and not thread-safe; passwd DB lookup is synchronous; expansion ownership is always heap-allocated; Cygwin has a special `/` handling branch to avoid `//` semantics; the `#if TEST` harness uses obsolete `gets`, but only in test code.
- Study notes: the split between “scan for expandable segment” and “expand one tilde word” is clean and is the main reuse boundary.

## `sources/binutils-gdb/readline/readline/tilde.h`
- Purpose: public header for the tilde-expansion API/ABI.
- Important symbols/config: `tilde_hook_func_t`, exported hook globals, exported prefix/suffix arrays, and function declarations for `tilde_expand`, `tilde_expand_word`, and `tilde_find_word`.
- Dependencies/integration: wrapped in `extern "C"` for C++; intended for consumers of `libtilde.a` or Readline-integrated callers.
- Risks: ownership is implicit but important: hook returns and expansion results must be malloc/free compatible; `tilde_find_word` is declared here but its implementation is not visible in the provided `tilde.c` body, so treat it as an ABI declaration whose definition is elsewhere or stale.
- Study notes: this file is mostly contract surface; the hooks are the extensibility mechanism worth remembering.

## `sources/binutils-gdb/readline/readline/undo.c`
- Purpose: undo-stack implementation for Readline line edits, including grouped operations and history-entry synchronization.
- Important symbols/config: `_rl_doing_an_undo`, `_rl_undo_group_level`, `rl_undo_list`, `alloc_undo_entry`, `rl_add_undo`, `rl_do_undo`, `rl_begin_undo_group`, `rl_end_undo_group`, `rl_modifying`, and `rl_revert_line`.
- Dependencies/integration: coupled to text editing (`rl_insert_text`, `rl_delete_text`, `rl_copy_text`), history state (`current_history`, `replace_history_entry`, `_hs_replace_history_data`), and vi/emacs commands that bracket edits with undo groups.
- Risks: undo nodes are also stored in history data, so pointer replacement/freeing logic is delicate; `rl_do_undo` has sentinel translation for `start/end == -1/-2`; caller bugs that mis-pair undo groups can leave inconsistent grouping semantics.
- Study notes: follow `rl_modifying` and `rl_do_undo` to see the intended inverse operations and how grouped edits become atomic for `u`/undo commands.

## `sources/binutils-gdb/readline/readline/util.c`
- Purpose: shared utility layer: word-classification helpers, abort/reset logic, buffer growth, simple tilde expansion command, string helpers, debug tracing, and optional Linux tty-audit emission.
- Important symbols/config: `_rl_allow_pathname_alphabetic_chars`, `rl_alphabetic`, `_rl_abort_internal`, `rl_copy_text`, `rl_extend_line_buffer`, `rl_tilde_expand`, `_rl_strindex`, `_rl_strnicmp/_rl_stricmp`, `rl_free`, and debug `_rl_trace/_rl_tropen`.
- Dependencies/integration: uses longjmp state (`_rl_top_level`), multibyte helpers, tilde expansion API, `xrealloc`, redisplay, and optionally `libaudit`/netlink when tty audit support is enabled.
- Risks: `rl_tilde_expand` tokenizes only on whitespace, so it is simpler than shell parsing; `rl_extend_line_buffer` mutates the global line buffer and then calls `_rl_set_the_line`; optional audit code silently drops failures and must respect kernel audit message size limits.
- Study notes: this file is a grab bag, but `rl_copy_text`, `rl_extend_line_buffer`, and `_rl_abort_internal` are the most structurally important helpers reused across the editor.

## `sources/binutils-gdb/readline/readline/vi_keymap.c`
- Purpose: static vi-mode keymap definitions for command/movement mode and insertion mode.
- Important symbols/config: `vi_movement_keymap` and `vi_insertion_keymap`, each a `KEYMAP_ENTRY_ARRAY` indexed by byte value; `KEYMAP_SIZE > 128` blocks define behavior for extended-byte inputs.
- Dependencies/integration: entries reference command functions implemented across Readline, especially `vi_mode.c` and `text.c`; `terminal.c` later binds discovered arrow sequences into these maps.
- Risks: tables are manually curated and easy to desynchronize from command semantics; many command-mode keys are intentionally null; insertion mode treats almost every printable and high-bit byte as `rl_insert`, so multibyte correctness depends on `rl_insert` rather than the map itself.
- Study notes: compare the same key across both arrays to understand mode switching; this file is declarative, not algorithmic.

## `sources/binutils-gdb/readline/readline/vi_mode.c`
- Purpose: vi emulation engine layered on top of the generic Readline editing primitives, including mode switches, operator-motion commands, redo, replace/overstrike, marks, searches, and word motions.
- Important symbols/config: `_rl_vi_last_command`, `_rl_vi_last_repeat`, `_rl_vi_last_motion`, `vi_insert_buffer`, `vi_replace_map`, `_rl_vimotion_cxt`, `_rl_vi_doing_insert`, `_rl_vi_redoing`, mark storage `vi_mark_chars[]`, and motion/textmod tables `vi_motion`/`vi_textmod`.
- Dependencies/integration: heavily depends on `text.c` editing commands, `undo.c` grouping, multibyte helpers, callback-mode state, and keymaps from `vi_keymap.c`. `rl_vi_movement_mode`/`rl_vi_insertion_mode` swap `_rl_keymap`.
- Risks: very stateful and branchy; redo logic depends on accurately capturing inserted/replaced text and last motion/search state; operator-motion flow temporarily appends a space to `rl_line_buffer` during motion evaluation; undo-group balancing is easy to break.
- Study notes: trace `rl_vi_change_to` or `rl_vi_delete_to` through `_rl_vimotion_cxt`, `rl_domove_motion_callback`, `_rl_vi_domove_motion_cleanup`, and `vidomove_dispatch`; that path explains most vi operator semantics.

## `sources/binutils-gdb/readline/readline/xfree.c`
- Purpose: minimal safe wrapper around `free` that ignores null pointers.
- Important symbols/config: `xfree(PTR_T string)`.
- Dependencies/integration: paired with `xmalloc.h`; used throughout Readline to simplify cleanup paths and unwind-protect callbacks.
- Risks: only null-safe, not double-free-safe; otherwise intentionally trivial.
- Study notes: this is part of the allocator ABI expected by other files, especially optional-buffer cleanup paths.

## `sources/binutils-gdb/readline/readline/xmalloc.c`
- Purpose: fail-fast allocation helpers for Readline.
- Important symbols/config: `xmalloc`, `xrealloc`, and internal `memory_error_and_abort`, which prints an error and exits with status `2`.
- Dependencies/integration: central allocator for readline/tilde code; callers assume success and do not check for `NULL`.
- Risks: process-terminating OOM behavior is acceptable for a CLI library but hostile to embedders that want recovery; there are no integer-overflow guards on requested sizes before allocation.
- Study notes: the code is intentionally tiny; the main design choice is “abort instead of propagate allocation failure.”

## `sources/binutils-gdb/readline/readline/xmalloc.h`
- Purpose: shared allocator declarations and compatibility typedefs.
- Important symbols/config: include guard, `READLINE_LIBRARY`-dependent include path for `rlstdc.h`, legacy `PTR_T` typedef, and prototypes for `xmalloc`, `xrealloc`, `xfree`.
- Dependencies/integration: included widely across Readline sources to normalize allocation API and pointer typing across older C dialects.
- Risks: legacy `PTR_T` compatibility baggage can obscure actual types; `xrealloc` is prototyped with `void *` while older code still uses `PTR_T`.
- Study notes: treat this as the allocator contract surface rather than a logic-bearing file.

## `sources/binutils-gdb/sim/MAINTAINERS`
- Purpose: project-maintenance metadata for the simulator subtree, not executable/build logic.
- Important symbols/config: maintainer ownership by architecture, global maintainers, authorized committers, and references to `gdb/MAINTAINERS` and `gdb/CONTRIBUTE`.
- Dependencies/integration: operationally tied to GDB project patch routing and review workflow, not runtime behavior.
- Risks: staleness is the main risk; there is no build-system enforcement of this ownership data.
- Study notes: useful for patch routing and subsystem ownership, but irrelevant to simulator ABI or code paths.

## `sources/binutils-gdb/sim/Makefile.am`
- Purpose: Automake top-level build script for the `sim/` subtree, orchestrating common code, generated includes, per-architecture local make fragments, and install/uninstall rules.
- Important symbols/config: `AUTOMAKE_OPTIONS`, `ACLOCAL_AMFLAGS`, `SIM_PRIMARY_TARGET`, placeholder aggregate vars (`pkginclude_HEADERS`, `noinst_LIBRARIES`, etc.), `AM_CFLAGS`, `AM_CPPFLAGS`, `SIM_COMPILE`, `nltvals`, and conditional `include .../local.mk` blocks keyed by `SIM_ENABLE_ARCH_*`.
- Dependencies/integration: depends on Automake/Libtool/DejaGnu, gnulib include fragments, `bfd/development.sh`, and arch-specific `local.mk` files. When `ENABLE_SIM`, it exports `include/sim/callback.h` and `include/sim/sim.h`.
- Risks: actual build graph is distributed across many included `local.mk` files, so behavior is non-local; custom cleanup/dependency rules must stay aligned with Automake; install naming logic for `run`/`libsim` varies by `SIM_PRIMARY_TARGET` and enabled architectures.
- Study notes: read this as the dispatcher: `common/local.mk`, `igen/local.mk`, `testsuite/local.mk`, then enabled arch `local.mk` files define the real per-target objects and artifacts.
