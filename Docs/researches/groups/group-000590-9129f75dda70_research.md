## `sources/binutils-gdb/readline/readline/histexpand.c`
Purpose: implements csh/bash-style history expansion, event lookup, word designators, substitution modifiers, and shell-ish tokenization for the standalone history library. Important symbols/configuration: exported tunables `history_expansion_char`, `history_subst_char`, `history_comment_char`, `history_no_expand_chars`, `history_quotes_inhibit_expansion`, `history_word_delimiters`, `history_inhibit_expansion_function`, and parser state like `search_string/search_match` plus `subst_lhs/subst_rhs`.

Dependencies/integration: calls core history APIs from `history.c`/`histsearch.c` (`history_get`, `current_history`, `history_search`, `history_search_prefix`, `history_arg_extract`, `history_offset`) and multibyte helpers from `mbutil.c`; uses shell quoting helpers from `rlshell.h` and allocator wrappers from `xmalloc.h`. Risks/study notes: this is heavily stateful and not thread-safe, does extensive manual index arithmetic and in-place parsing, and tokenization only approximates shell grammar; multibyte branches add more edge cases around delimiters, quoting, and substitution boundaries.

## `sources/binutils-gdb/readline/readline/histfile.c`
Purpose: reads, writes, appends, and truncates persistent history files, including timestamped and multiline-entry formats. Important symbols/configuration: `history_file_version`, `history_write_timestamps`, `history_multiline_entries`, `history_lines_read_from_file`, `history_lines_written_to_file`, plus helpers for default filename selection, temp files, symlink-aware rename/restore, and optional `mmap` I/O.

Dependencies/integration: builds on `history.h` entry APIs (`add_history`, `add_history_time`) and the private `_hs_append_history_line` from `history.c`; also depends on `posixstat.h`, OS `open/read/write/rename/chown`, `sh_get_env_value`, and platform feature macros like `HISTORY_USE_MMAP` and `_WIN32`. Risks/study notes: file handling is portability-heavy and security-sensitive; `history_truncate_file()` assigns `history_lines_written_to_file = orig_lines - lines` on the shared exit path even though `orig_lines` is only initialized later, and multiline/timestamp mode is inferred heuristically from file contents and global comment-char state.

## `sources/binutils-gdb/readline/readline/histlib.h`
Purpose: internal-only glue header for the history library, defining utility macros, error codes, search/write mode flags, and private cross-file declarations. Important symbols/configuration: string/character macros (`STREQ`, `STREQN`, `savestring`, `whitespace`, `_rl_digit_p`, `member`, `FREE`), expansion error codes, search mode flags, and private externs like `_hs_history_patsearch`, `_hs_replace_history_data`, `_hs_at_end_of_history`, `_hs_append_history_line`.

Dependencies/integration: included by most history implementation files to share conventions without exposing them in the public API. Risks/study notes: many helpers are macros with side-effect sensitivity; `savestring` and `HISTENT_BYTES`-style consumers assume non-null strings, and `FREE` does not clear pointers.

## `sources/binutils-gdb/readline/readline/history.c`
Purpose: owns the in-memory history list, navigation cursor, entry allocation/copy/free, stifling, replacement, and mutation primitives. Important symbols/configuration: static `the_history`, `history_stifled`, `history_size`, and exported globals `history_length`, `history_offset`, `history_base`, `history_max_entries`, `max_input_history`; public entry points include `add_history`, `remove_history`, `replace_history_entry`, `clear_history`, and state snapshot helpers.

Dependencies/integration: this is the backing store used by `histsearch.c`, `histexpand.c`, `histfile.c`, and readline-side history navigation in `misc.c`; it uses allocator wrappers and the timestamp convention consumed by `histfile.c`. Risks/study notes: API callers can directly receive and mutate the raw `HIST_ENTRY **` array via `history_list()`, `history_set_history_state()` blindly trusts external pointers, `history_total_bytes()` assumes non-null timestamps, and `stifle_history()` resets `history_base` to the count removed rather than clearly incrementing from the previous base, which is worth checking against expected logical numbering.

## `sources/binutils-gdb/readline/readline/history.h`
Purpose: public history-library API and ABI surface. Important symbols/configuration: `HIST_ENTRY`, `HISTORY_STATE`, `HS_HISTORY_VERSION`, exported globals controlling expansion and file I/O, and function declarations for list management, search, file persistence, expansion, tokenization, and history navigation.

Dependencies/integration: consumed both by the standalone history code and by readline editing commands such as yank-last-arg, incremental search, and history movement. Risks/study notes: this header exports many mutable globals, so behavior can be changed process-wide at runtime; ABI-sensitive struct layout and macros like `HISTENT_BYTES` assume callers obey internal invariants.

## `sources/binutils-gdb/readline/readline/history.pc.in`
Purpose: pkg-config metadata template for installing the History library. Important symbols/configuration: autotools substitutions for `prefix`, `exec_prefix`, `libdir`, `includedir`, `Version`, and linker/interface lines `Libs: -L${libdir} -lhistory` and `Cflags: -I${includedir}`.

Dependencies/integration: consumed at build/install time by pkg-config-aware downstream projects. Risks/study notes: minimal metadata means consumers only get `-lhistory` and the include path; any transitive readline/libc feature expectations are outside this file.

## `sources/binutils-gdb/readline/readline/histsearch.c`
Purpose: provides anchored, substring, and optional pattern-based search over the in-memory history list. Important symbols/configuration: global `history_search_delimiter_chars`, internal `history_search_internal()`, public `history_search`, `history_search_prefix`, `history_search_pos`, and private `_hs_history_patsearch()` which adapts wildcard patterns for `fnmatch()`.

Dependencies/integration: reads `history_offset/history_length` and the raw list from `history.c`; `histexpand.c` uses these routines for `!string` and `!?string?` event expansion. Risks/study notes: searches are linear over entries and often linear within each line, pattern support is compile-time and mutates the effective search string by auto-prefixing/suffixing `*`, and all successful searches update global `history_offset` as a side effect.

## `sources/binutils-gdb/readline/readline/input.c`
Purpose: low-level input buffering, polling, timeout handling, and key acquisition for readline, including select/pselect/SIGALRM and Windows console branches. Important symbols/configuration: hook pointers `rl_event_hook`, `rl_signal_event_hook`, `rl_timeout_event_hook`, `rl_input_available_hook`, `rl_getc_function`; the ring buffer `ibuffer` with `push_index/pop_index`; timeout APIs `rl_set_keyboard_input_timeout`, `rl_set_timeout`, `rl_timeout_remaining`, and key readers `rl_read_key`, `rl_getc`.

Dependencies/integration: central to the entire editor loop, feeding keymaps, isearch, macros, and bracketed paste; uses RL state macros from internal headers, multibyte helpers from `mbutil.c`, and system `select/pselect/ioctl/read/fcntl/signal` APIs. Risks/study notes: behavior is highly platform-conditional and signal-sensitive, with subtle EOF/EINTR/EAGAIN paths; the buffer code intentionally uses a sentinel slot and wrap rules that are easy to misread, and timeout behavior differs materially depending on whether select-like APIs are available.

## `sources/binutils-gdb/readline/readline/isearch.c`
Purpose: implements interactive incremental forward/reverse history search, including callback-mode continuation. Important symbols/configuration: `_rl_isearch_terminators`, global `_rl_iscxt`, `last_isearch_string`, context alloc/free helpers, and the core dispatcher `_rl_isearch_dispatch()` that interprets search keys, direction changes, rubout, yank, bracketed paste, and termination.

Dependencies/integration: consumes `history_list()` and readline line/prompt/keymap state, calls `rl_read_key()` from `input.c`, uses multibyte utilities from `mbutil.c`, and shares command bindings from keymaps and editing functions. Risks/study notes: the state machine is dense and relies on saved pointers to history lines and the current buffer; duplicate-line skipping and callback cleanup are subtle, and search behavior depends on live keymap interpretation rather than a fixed command set.

## `sources/binutils-gdb/readline/readline/keymaps.c`
Purpose: constructs, copies, and frees readline keymaps and pulls in the built-in emacs/vi maps. Important symbols/configuration: `rl_make_bare_keymap`, `rl_empty_keymap`, `rl_copy_keymap`, `rl_make_keymap`, `rl_discard_keymap`, `rl_free_keymap`, plus compile-time inclusion of `emacs_keymap.c` and optionally `vi_keymap.c`.

Dependencies/integration: used by virtually all command dispatch paths, mode switching in `misc.c`, macro/isearch dispatch, and paren matching rebinding. Risks/study notes: `rl_copy_keymap()` is shallow for macro strings and nested keymaps, so freeing both original and copy can double-free shared children; direct inclusion of generated C fragments tightly couples build composition to this translation unit.

## `sources/binutils-gdb/readline/readline/keymaps.h`
Purpose: public/internal keymap type definitions and keymap-manipulation declarations. Important symbols/configuration: `KEYMAP_ENTRY`, `Keymap`, `KEYMAP_SIZE` fixed at 257 with `ANYOTHERKEY` as the subsequence slot, and entry type tags `ISFUNC`, `ISKMAP`, `ISMACR`.

Dependencies/integration: shared by dispatch, binding, mode switching, isearch, macro execution, and paren matching. Risks/study notes: this is ABI-shaping; consumers must respect ownership and entry-type rules, and the fixed table size constrains how key sequences are represented.

## `sources/binutils-gdb/readline/readline/kill.c`
Purpose: manages the kill ring and implements kill/yank/yank-pop, history-argument yanking, and bracketed-paste helpers. Important symbols/configuration: static kill-ring state `rl_kill_ring`, `rl_kill_index`, `rl_kill_ring_length`, `rl_max_kills`, and command entry points like `rl_kill_text`, `rl_yank`, `rl_yank_pop`, `rl_yank_nth_arg`, `rl_yank_last_arg`, `rl_bracketed_paste_begin`, `_rl_bracketed_text`.

Dependencies/integration: uses core line-editing primitives, history extraction from `history_arg_extract()`, raw key reads from `input.c`, and mode/keymap state from readline internals. Risks/study notes: `rl_set_retained_kills()` is a stub that does not change retention, kill-ring ownership depends on command sequencing via `_rl_last_command_was_kill`, and bracketed-paste parsing mixes input consumption with macro recording and active-region updates.

## `sources/binutils-gdb/readline/readline/m4/codeset.m4`
Purpose: autoconf probe for `nl_langinfo(CODESET)` support. Important symbols/configuration: macro `AM_LANGINFO_CODESET`, cache variable `am_cv_langinfo_codeset`, and `AC_DEFINE(HAVE_LANGINFO_CODESET)` on success.

Dependencies/integration: enables the fast path used by `nls.c` for UTF-8/codeset detection. Risks/study notes: it proves compile/link availability, not semantic correctness of returned codeset strings across platforms.

## `sources/binutils-gdb/readline/readline/macro.c`
Purpose: implements keyboard macro definition, nesting, execution, and inspection. Important symbols/configuration: global `rl_executing_macro`, builders `current_macro/current_macro_size/current_macro_index`, nested stack `saved_macro`, `MAX_MACRO_LEVEL`, and entry points such as `_rl_with_macro_input`, `_rl_next_macro_key`, `rl_start_kbd_macro`, `rl_end_kbd_macro`, `rl_call_last_kbd_macro`.

Dependencies/integration: feeds directly into `rl_read_key()` in `input.c`, records keys during command execution, and uses RL state flags to distinguish macro definition from macro playback. Risks/study notes: nesting-depth protection checks `macro_level > MAX_MACRO_LEVEL` before incrementing, so the effective maximum is worth validating; ownership is internal and recursive/mutually nested macros can still create hard-to-debug control flow.

## `sources/binutils-gdb/readline/readline/mbutil.c`
Purpose: shared multibyte/UTF-8 utility layer for readline and history, handling byte/character boundary discovery, width-aware motion, and locale-sensitive decoding. Important symbols/configuration: globals `rl_byte_oriented` and `_rl_utf8locale`, UTF-8 parser helpers, and public-ish internals `_rl_get_char_len`, `_rl_adjust_point`, `_rl_compare_chars`, `_rl_char_value`, `_rl_find_next_mbchar`, `_rl_find_prev_mbchar`.

Dependencies/integration: used by history expansion/tokenization, input reading, incremental search, and other editing commands that need character-aware indexing. Risks/study notes: invalid sequences usually fall back to byte-wise behavior, global locale flags make behavior process-wide, and there are parallel UTF-8-specific and generic `mbrlen/mbtowc` paths that must stay semantically aligned.

## `sources/binutils-gdb/readline/readline/misc.c`
Purpose: collects numeric-argument handling, readline/history bridge code, history navigation commands, saved-line/undo preservation, operate-and-get-next, and editing-mode toggles. Important symbols/configuration: `_rl_argcxt`, `_rl_history_preserve_point`, `_rl_history_saved_point`, `_rl_saved_line_for_history`, argument APIs (`rl_digit_argument`, `rl_universal_argument`) and history commands (`rl_get_previous_history`, `rl_get_next_history`, `rl_fetch_history`, `rl_operate_and_get_next`, `rl_clear_history`, `rl_vi_editing_mode`, `rl_emacs_editing_mode`).

Dependencies/integration: depends on both public history APIs and readline-private undo/prompt/keymap state; this is the main integration layer between the editor and the standalone history store. Risks/study notes: it stores `UNDO_LIST *` in `HIST_ENTRY.data`, so ownership and aliasing are delicate; `rl_clear_history()` is not the same as `history.c`’s `clear_history()`, and the revert/replace helpers are destructive to attached undo state.

## `sources/binutils-gdb/readline/readline/nls.c`
Purpose: initializes locale state, enables 8-bit/meta behavior, and detects UTF-8/codesets for readline. Important symbols/configuration: `_rl_current_locale`, `_rl_init_locale`, `_rl_init_eightbit`, `_rl_reset_locale`, `utf8locale()`, `_rl_set_localevars()`, and the fallback codeset normalization/parsing logic when `setlocale`/`nl_langinfo` are unavailable.

Dependencies/integration: drives `mbutil.c` via `_rl_utf8locale` and toggles global readline behavior flags like `_rl_meta_flag`, `_rl_convert_meta_chars_to_ascii`, `_rl_output_meta_chars`; uses `sh_get_env_value` and optional `HAVE_LANGINFO_CODESET`. Risks/study notes: locale handling is global and mutable, fallback parsing only recognizes a constrained set of names, and correctness depends on environment variables plus libc behavior matching expectations.

## `sources/binutils-gdb/readline/readline/parens.c`
Purpose: implements optional blink-matching-paren behavior by rebinding closing delimiters to `rl_insert_close`. Important symbols/configuration: `rl_blink_matching_paren`, `_paren_blink_usec`, `_rl_enable_paren_matching()`, `rl_set_paren_blink_timeout()`, `find_matching_open()`.

Dependencies/integration: mutates emacs and vi insertion keymaps, uses redisplay and input-timeout infrastructure from readline, and consults `rl_basic_quote_characters` while scanning backward. Risks/study notes: matching is purely lexical and quote-aware only at a simple delimiter level, not full shell syntax; in the `select` path it passes `1` as `nfds` to `_rl_timeout_select()` even though it sets the bit for `fileno(rl_instream)`, which is suspicious if the fd is not `0`.

## `sources/binutils-gdb/readline/readline/parse-colors.c`
Purpose: parses `LS_COLORS` into readline’s internal color indicator table and extension-color list. Important symbols/configuration: `_rl_color_indicator[]` defaults, `get_funky_string()` escape parser, and `_rl_parse_colors()` which handles standard indicator keys and `*.ext=value` overrides under `COLOR_SUPPORT`.

Dependencies/integration: uses environment access from `rlshell.h`, color types from `colors.h`, storage declarations from `parse-colors.h`, and reports syntax problems through `_rl_errmsg`; results drive colored completion/stat display elsewhere. Risks/study notes: parsed strings point into one shared `color_buf`, so ownership is centralized and reparse behavior matters; parser errors free accumulated state and disable colored stats, and the whole subsystem is not reentrant.

## `sources/binutils-gdb/readline/readline/parse-colors.h`
Purpose: companion declarations/constants for color parsing. Important symbols/configuration: `_rl_parse_colors()`, indicator-name table `indicator_name[]`, and `static char *color_buf`.

Dependencies/integration: intended for `parse-colors.c` and color-support code. Risks/study notes: defining `static` storage in the header means every translation unit that includes it gets its own `indicator_name` and `color_buf`, which is harmless only if inclusion is tightly controlled.

## `sources/binutils-gdb/readline/readline/posixdir.h`
Purpose: portability wrapper around directory-entry headers and field availability. Important symbols/configuration: `D_NAMLEN`, `REAL_DIR_ENTRY`, `D_INO_AVAILABLE`, `D_FILENO_AVAILABLE`, and compatibility mapping from `d_ino` to `d_fileno`.

Dependencies/integration: supports file/completion code that wants a consistent directory API across libc variants. Risks/study notes: this is macro-heavy and feature-macro-driven, so subtle platform misdetection changes behavior at compile time rather than failing loudly.

## `sources/binutils-gdb/readline/readline/posixjmp.h`
Purpose: wraps `setjmp.h` to normalize `setjmp`/`longjmp` versus `sigsetjmp`/`siglongjmp`. Important symbols/configuration: `procenv_t`, `setjmp_nosigs`, `setjmp_sigs`, `_rl_longjmp`, `sh_longjmp`, controlled by `HAVE_POSIX_SIGSETJMP`.

Dependencies/integration: used by signal/error-handling code that needs to preserve or ignore signal masks portably. Risks/study notes: semantics differ depending on build configuration, and the comment explicitly requires inclusion after `config.h`.

## `sources/binutils-gdb/readline/readline/posixselect.h`
Purpose: lightweight portability wrapper for `select`-family includes and timeval conversion. Important symbols/configuration: synthesized `HAVE_SELECT`, `USEC_PER_SEC`, and `USEC_TO_TIMEVAL(us, tv)`.

Dependencies/integration: used by `input.c` and `parens.c` timeout logic. Risks/study notes: it relies on preprocessor environment to choose the right headers and provides only basic microsecond splitting with no overflow protection.

## `sources/binutils-gdb/readline/readline/posixstat.h`
Purpose: normalizes `stat(2)` file-type and permission macros for nonconforming platforms. Important symbols/configuration: fallback definitions for `S_IF*`, `S_IS*`, `S_IRWX*`, `S_IRUGO/S_IWUGO/S_IXUGO`, plus recovery from `STAT_MACROS_BROKEN`.

Dependencies/integration: used by file/history code such as `histfile.c` and any path-sensitive readline components needing portable file-mode tests. Risks/study notes: it rewrites standard macro space aggressively, so include ordering matters and platform quirks can silently change which predicates are available.
