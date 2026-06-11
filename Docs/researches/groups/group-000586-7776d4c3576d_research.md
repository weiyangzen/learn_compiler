## `sources/binutils-gdb/readline/readline/bind.c`
- Purpose: implements Readline’s key binding layer, `.inputrc` parsing, runtime variable binding, keymap naming, and dump/introspection helpers.
- Important symbols: `rl_bind_key`, `rl_bind_keyseq`, `rl_generic_bind`, `rl_translate_keyseq`, `rl_parse_and_bind`, `rl_read_init_file`, `rl_variable_bind`, `rl_variable_value`, `rl_get_keymap_by_name`, `rl_set_keymap_name`, and exported `rl_binding_keymap`.
- Configuration and parsing: supports `set` directives, quoted key sequences/macros, `$if/$else/$endif/$include`, version comparisons, terminal/mode conditionals, and per-variable conditional checks. Boolean and string variables are table-driven via `boolean_varlist` and `string_varlist`.
- Dependencies: tightly coupled to internal readline state and helpers from `readline.h`, `history.h`, `rlprivate.h`, `rlshell.h`, `xmalloc.h`, plus keymap macros/constants from `rldefs.h`/`chardefs.h` transitively. File loading uses `open/read/fstat`, tilde expansion, and environment access (`INPUTRC`).
- Integration role: this is the control plane for user customization. Other editing/completion code consumes the resulting `_rl_keymap`, variable values, and parser side effects.
- Risks: `rl_untranslate_keyseq` returns a static buffer, so it is not reentrant/thread-safe; `_rl_read_file` does a single `read`, so short reads are not retried; `$include` recursion has no visible depth guard; `rl_parse_and_bind` detects `:=` equivalency syntax but currently returns success without implementing the binding; recursive keymap traversal in unbind/query helpers can grow with nested maps.
- Study notes: follow the flow `rl_read_init_file -> _rl_read_init_file -> rl_parse_and_bind -> rl_bind_* / rl_variable_bind`. For key semantics, `rl_translate_keyseq` and `rl_generic_bind` are the central routines.

## `sources/binutils-gdb/readline/readline/callback.c`
- Purpose: provides the callback/event-loop integration API so applications can drive readline incrementally from `select`/poll style loops instead of blocking in `readline()`.
- Important symbols: `rl_callback_handler_install`, `rl_callback_read_char`, `rl_callback_handler_remove`, `rl_callback_sigcleanup`, `rl_persistent_signal_handlers`, `_rl_callback_func`, and `_rl_callback_data`.
- State handling: `rl_callback_read_char` is a dispatcher over many readline internal states (`RL_STATE_ISEARCH`, `RL_STATE_NSEARCH`, `RL_STATE_VIMOTION`, `RL_STATE_NUMERICARG`, `RL_STATE_MULTIKEY`, callback sub-functions). It preserves `_rl_top_level` with `setjmp`/`sigsetjmp` and handles timeout longjmps.
- Dependencies: gated by `READLINE_CALLBACKS`; relies on readline internals like `readline_internal_setup`, `readline_internal_teardown`, redisplay hooks, signal setup/clear, and internal callback contexts (`_rl_iscxt`, `_rl_argcxt`, `_rl_kscxt`, etc.).
- Integration role: bridges external event loops with the normal readline state machine while trying to limit when readline owns the terminal and signal handlers.
- Risks: signal ownership is subtle, especially with `rl_persistent_signal_handlers`; recursive self-calls in `rl_callback_read_char` when pending input exists can deepen stack; missing handler is treated as fatal via `abort()`; cleanup correctness depends on matching `RL_STATE_*` cases in both dispatcher and `rl_callback_sigcleanup`.
- Study notes: the lifecycle is `install -> repeated read_char -> line callback -> optional auto-rearm -> remove`. Compare signal behavior when `rl_persistent_signal_handlers` is `0` versus nonzero.

## `sources/binutils-gdb/readline/readline/chardefs.h`
- Purpose: centralizes readline’s character classification and ASCII/control/meta manipulation macros in a portability-friendly header.
- Important symbols: `CTRL`, `META`, `UNCTRL`, `UNMETA`, `CTRL_CHAR`, `META_CHAR`, `largest_char`, `whitespace`, `_rl_to_upper`, `_rl_to_lower`, `_rl_digit_p`, `ISOCTAL`, `HEXVALUE`, and constants like `ESC`, `RUBOUT`, `TAB`, `RETURN`.
- Configuration: behavior changes based on `HAVE_CONFIG_H`, available C library headers, and whether ctype calls are assumed safe for all inputs (`IN_CTYPE_DOMAIN`, `NON_NEGATIVE`).
- Dependencies: wraps `<ctype.h>` and optionally `<string.h>/<strings.h>`; many `.c` files depend on these macros for portable single-byte editing semantics.
- Integration role: foundational header for parsing key sequences, identifying control/meta characters, and avoiding undefined ctype behavior on negative `char` values.
- Risks: explicitly documented as single-byte ASCII oriented; meta/control logic assumes 8-bit characters (`largest_char == 255`), which can clash conceptually with multibyte/Unicode handling elsewhere; macro-heavy API can obscure types and evaluation rules.
- Study notes: this file explains many magic tests used in `bind.c` and `complete.c`, especially key translation and display of control characters.

## `sources/binutils-gdb/readline/readline/colors.c`
- Purpose: emits ANSI/color indicator sequences for completion listings, based on file type and extension rules derived elsewhere from `LS_COLORS`.
- Important symbols: `_rl_put_indicator`, `_rl_set_normal_color`, `_rl_print_prefix_color`, `_rl_print_color_indicator`, `_rl_prep_non_filename_text`, `_rl_color_ext_list`, and `RL_COLOR_PREFIX_EXTENSION`.
- File classification: uses `stat`/`lstat` and mode bits to map paths onto `enum indicator_no` values like `C_DIR`, `C_EXEC`, `C_LINK`, `C_MISSING`, plus suffix-based overrides from `_rl_color_ext_list`.
- Dependencies: compiled only with `COLOR_SUPPORT`; depends on `colors.h`, `readline.h`, `rldefs.h`, `posixstat.h`, `rl_outstream`, and optional `rl_filename_stat_hook`.
- Integration role: called by completion display code to color filenames and optionally highlight the common completion prefix.
- Risks: return convention is inverted from usual C booleans (`0` means a color sequence was printed); capability coloring is visibly stubbed out with `&& 0`; extension lookup is linear; behavior for symlinks depends on indicator contents such as `C_LINK == "target"`; memory deallocation uses `free(filename)` rather than `xfree`.
- Study notes: `_rl_print_color_indicator` is the main decision routine; `restore_default_color`/`_rl_prep_non_filename_text` show how readline resets terminal attributes around colored filename output.

## `sources/binutils-gdb/readline/readline/colors.h`
- Purpose: declares readline’s internal color data structures, enums, and helper APIs shared by color parsing and display code.
- Important symbols: `struct bin_str`, `COLOR_EXT_TYPE`, extern `_rl_color_indicator[]`, extern `_rl_color_ext_list`, `FILETYPE_INDICATORS`, `enum indicator_no`, `enum filetype`, and `C_PREFIX`.
- Configuration: provides a local `bool` fallback when `<stdbool.h>` is unavailable, including a Tandem-specific `_Bool` workaround.
- Dependencies: minimal header surface, but enum ordering and array declarations must match implementation files such as color parsing and `colors.c`.
- Integration role: this is effectively the ABI contract for readline’s internal color subsystem: indicator indices, extension lists, and output helpers all depend on it.
- Risks: enum/index ordering is fragile because arrays are indexed by `indicator_no`; `FILETYPE_INDICATORS` must stay aligned with `enum filetype`; fallback `bool` typedefs can interact awkwardly with foreign code if included broadly.
- Study notes: read this before `colors.c`; it defines the meaning of each indicator slot and clarifies that extension coloring is a linked list, not a hash table.

## `sources/binutils-gdb/readline/readline/compat.c`
- Purpose: exports legacy function names as thin wrappers around current `rl_*` APIs for backward compatibility.
- Important symbols: wrapper entry points such as `free_undo_list`, `maybe_save_line`, `maybe_replace_line`, `ding`, `crlf`, `alphabetic`, `completion_matches`, `username_completion_function`, and `filename_completion_function`.
- Dependencies: depends only on public-ish readline declarations from `rlstdc.h` and `rltypedefs.h`, plus external `rl_*` symbols defined elsewhere.
- Integration role: preserves source/binary compatibility for older consumers without duplicating behavior.
- Risks: wrappers inherit all current semantics from the modern functions, so compatibility is naming/linkage-oriented rather than behavioral emulation; no warnings or annotations signal deprecation.
- Study notes: low complexity file; useful mainly to understand exported legacy surface area.

## `sources/binutils-gdb/readline/readline/complete.c`
- Purpose: implements readline’s completion engine, including word-boundary detection, match generation, duplicate filtering, display/paging, filename completion, username completion, and menu completion modes.
- Important symbols: public entry points `rl_complete`, `rl_possible_completions`, `rl_insert_completions`, `rl_complete_internal`, `rl_completion_matches`, `rl_filename_completion_function`, `rl_menu_complete`, `rl_old_menu_complete`; numerous tunables such as `_rl_complete_show_all`, `_rl_match_hidden_files`, `_rl_completion_case_fold`, `rl_completion_query_items`, `rl_filename_completion_desired`, and hook pointers like `rl_attempted_completion_function`.
- Dependencies: heavy integration with readline internals (`rl_line_buffer`, undo, redisplay, signals, state bits), filesystem and directory APIs, password database APIs, multibyte helpers (`rlmbutil.h`), and optional visible-stats/color subsystems.
- Integration role: this is the main completion pipeline. Typical flow is `rl_complete* -> _rl_find_completion_word -> gen_completion_matches -> postprocess_matches -> insert/display`. Application hooks can replace almost every phase.
- Match/display behavior: supports quoted-word completion, filename dequoting/requoting, common-prefix insertion, paging with `--More--`, horizontal or vertical listings, visible stat suffixes, and colorized prefixes/file types.
- Risks: extensive static state makes the subsystem non-reentrant and hard to reason about under nested or asynchronous use; hook ownership conventions are delicate (`rl_filename_rewrite_hook`, completion generators, ignore hooks); signal interruption paths must free partially-built match lists correctly; quoting/dequoting logic is complex and easy to break; directory scanning and extension checks are linear.
- Study notes: start with `rl_complete_internal`, then read `_rl_find_completion_word`, `gen_completion_matches`, `postprocess_matches`, and `rl_filename_completion_function`. Menu completion (`rl_menu_complete`/`rl_old_menu_complete`) keeps its own static cycle state and is worth studying separately.
  
## `sources/binutils-gdb/readline/readline/config.h.in`
- Purpose: hand-maintained autoconf template for readline’s portability feature macros.
- Important symbols/configuration: `HAVE_*` probes for functions/headers/types, signal and multibyte feature flags, build toggles like `NO_MULTIBYTE_SUPPORT`, `_FILE_OFFSET_BITS`, `STAT_MACROS_BROKEN`, `WCWIDTH_BROKEN`, and derived fallback `TERMIOS_MISSING`.
- Dependencies: consumed by many source files through `#if defined(HAVE_CONFIG_H)`; actual values are supplied by configure-time generation of `config.h`.
- Integration role: governs which portability branches compile in files like `bind.c`, `callback.c`, `colors.c`, `complete.c`, and `chardefs.h`.
- Risks: because it is maintained by hand, drift from `configure` logic is possible; many macros materially change behavior, not just optional optimizations; broad portability fallbacks like `TERMIOS_MISSING` affect terminal handling across the library.
- Study notes: this file explains why the source uses many conditional includes and alternate code paths. For this subset, focus on `READLINE_CALLBACKS`, `COLOR_SUPPORT`, multibyte-related probes, signal probes, and filesystem/header availability.
