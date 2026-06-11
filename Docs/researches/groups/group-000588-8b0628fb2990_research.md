## `sources/binutils-gdb/readline/readline/display.c`
Purpose: core Readline redisplay engine. It expands prompts, builds the next rendered line, diffs it against the current screen image, and emits minimal terminal updates.

Important symbols/configuration:
- `struct line_state`, `line_state_visible`, `line_state_invisible`: double-buffered rendered state.
- Prompt state: `local_prompt`, `local_prompt_prefix`, `prompt_visible_length`, `prompt_physical_chars`, `prompt_last_invisible`, `local_prompt_newlines`.
- Cursor/display state: `_rl_last_c_pos`, `_rl_last_v_pos`, `_rl_vis_botlin`, `wrap_offset`, `visible_wrap_offset`.
- Major entry points: `rl_redisplay`, `rl_expand_prompt`, `_rl_strip_prompt`, `rl_on_new_line`, `rl_forced_update_display`, `_rl_redisplay_after_sigwinch`.
- Terminal update helpers: `update_line`, `_rl_move_cursor_relative`, `_rl_move_vert`, `_rl_clear_to_eol`, `open_some_spaces`, `delete_chars`.
- Multibyte path is gated by `HANDLE_MULTIBYTE`; prompt invisibility markers are `RL_PROMPT_START_IGNORE`/`RL_PROMPT_END_IGNORE`.

Dependencies:
- Internal Readline headers: `rldefs.h`, `rlmbutil.h`, `tcap.h`, `readline.h`, `history.h`, `rlprivate.h`, `xmalloc.h`.
- Terminal capability globals/functions such as `_rl_term_up`, `_rl_term_IC`, `_rl_output_some_chars`, `tputs`.
- Global editing state: `rl_prompt`, `rl_line_buffer`, `rl_point`, `rl_end`, `rl_mark`, history/undo state.

Integration role:
- This is the bridge between logical editing state and physical terminal I/O.
- Prompt expansion feeds redisplay and message/echo-area features.
- History mark highlighting, active region highlighting, horizontal scrolling, wrapping, SIGWINCH recovery, and final line cleanup all converge here.

Risks:
- Extremely stateful; many globals must remain mutually consistent.
- `_rl_last_c_pos` means different things in byte vs multibyte modes, which drives many compensating branches.
- Prompt invisible-character accounting is subtle and spread across `expand_prompt`, `rl_redisplay`, `update_line`, and `_rl_move_cursor_relative`.
- Heavy macro use (`WRAP_OFFSET`, `VIS_LINE`, `CHECK_LPOS`) obscures invariants.
- Several legacy/platform branches (`__DJGPP__`, `__MSDOS__`, termcap capability checks) increase test surface.

Study notes:
- Read in order: prompt expansion (`expand_prompt`/`rl_expand_prompt`) -> line construction in `rl_redisplay` -> diff/update logic in `update_line`.
- The visible/invisible buffers are rendered byte buffers plus parallel “face” buffers for standout highlighting.
- Quick redisplay is an optimization for simple single-line updates; it is explicitly disabled when wrapping complicates correctness.

## `sources/binutils-gdb/readline/readline/emacs_keymap.c`
Purpose: static key binding tables for Readline’s Emacs editing mode.

Important symbols/configuration:
- `emacs_standard_keymap`: base bindings for control keys, printable ASCII, rubout, and optional 8-bit range.
- `emacs_meta_keymap`: bindings for Meta-prefixed commands.
- `emacs_ctlx_keymap`: secondary dispatch table for `C-x` sequences.
- Entry format is `KEYMAP_ENTRY_ARRAY` with `ISFUNC` or `ISKMAP`; nested maps point at `emacs_meta_keymap`/`emacs_ctlx_keymap`.

Dependencies:
- Only includes `readline.h`, but references many exported Readline command functions such as `rl_forward_char`, `rl_complete`, `rl_yank_pop`, `rl_do_lowercase_version`.

Integration role:
- Supplies the default dispatch tables consumed by Readline’s keymap machinery.
- Encodes the library’s baked-in Emacs UX, including fallthrough to insertion for printable characters.

Risks:
- Many entries are null function pointers; callers must treat them as unbound commands.
- `KEYMAP_SIZE > 128` changes the ABI-visible table size and 8-bit behavior at compile time.
- Comments/documentation can drift from actual bound function names because the tables are hand-written.

Study notes:
- This file is data-heavy, not algorithmic.
- The most important structure is the nesting: `C-[` enters meta bindings, `C-x` enters the ctl-x map.

## `sources/binutils-gdb/readline/readline/examples/Makefile.in`
Purpose: autotools-style build/install recipe for Readline example programs.

Important symbols/configuration:
- Uses substituted configure variables: `@CC@`, `@CFLAGS@`, `@LDFLAGS@`, `@TERMCAP_LIB@`, `@BUILD_DIR@`, `@EXEEXT@`, `@OBJEXT@`.
- `LOCAL_CFLAGS` defines `READLINE_LIBRARY` and embeds `RL_LIBRARY_VERSION`.
- `READLINE_LIB=../libreadline.a`, `HISTORY_LIB=../libhistory.a`.
- `asan` target adds address-sanitizer flags.
- `install` copies example source files, not binaries, into `$(datadir)/readline`.

Dependencies:
- Builds examples against local static libraries in the parent directory plus terminal library.
- `rlptytest` additionally links `$(LIBUTIL)`.

Integration role:
- Documents which examples are first-class (`EXECUTABLES`) versus extra (`OTHEREXE`).
- Useful as a map from source files to library dependencies.

Risks:
- `histexamp`, `hist_erasedups`, and `hist_purgecmd` link with `-lhistory` literally instead of `$(HISTORY_LIB)`, so successful linking depends on library search path behavior.
- `SOURCES` includes files that are installed but not built here (`excallback.c`, `manexamp.c`, `rl-fgets.c`).
- Example build behavior is configuration-sensitive because many flags are substituted.

Study notes:
- Good reference for which examples are intended to compile in-tree.
- The `asan` target is the only visible built-in verification aid.

## `sources/binutils-gdb/readline/readline/examples/excallback.c`
Purpose: demonstrates Readline’s callback/alternate interface, including runtime prompt switching.

Important symbols/configuration:
- `main` installs a callback with `rl_callback_handler_install(get_prompt(), process_line)` and drives input via `select` + `rl_callback_read_char`.
- `change_prompt` is bound with `rl_add_defun(..., CTRL('t'))`.
- Manual terminal tweaking uses `termios`: disables `ICANON`, sets `VTIME=1`.
- Global buffers: `prompt_buf[40]`, `line_buf[256]`.

Dependencies:
- POSIX I/O and terminal APIs: `select`, `termios`, `tcgetattr`, `tcsetattr`, `sleep`.
- Readline callback API and `rl_line_buffer`, `rl_insert_text`, `rl_refresh_line`.

Integration role:
- Example of integrating Readline into an application-controlled event loop instead of blocking `readline()`.
- Also shows prompt replacement by reinstalling the callback handler.

Risks:
- `change_prompt` is declared `int` but has no return statement.
- Uses fixed-size `strcpy`/`sprintf` into small buffers.
- Terminal settings are restored only on EOF path in `process_line`; abnormal exit/signals are not handled.
- Uses undocumented `rl_refresh_line(0, 0)` per its own comment.

Study notes:
- The key lesson is that the callback API leaves more terminal-management responsibility with the caller.
- Prompt changing is implemented by reinstalling the handler, not by mutating a live `rl_prompt`.

## `sources/binutils-gdb/readline/readline/examples/fileman.c`
Purpose: small interactive shell showing readline history/completion integration around simple file-management commands.

Important symbols/configuration:
- `COMMAND` table maps command names to `rl_icpfunc_t *func` and docs.
- Readline setup: `rl_readline_name = "FileMan"` and `rl_attempted_completion_function = fileman_completion`.
- Completion path: `fileman_completion` -> `rl_completion_matches` -> `command_generator`.
- Command execution path: `execute_line` -> `find_command` -> concrete `com_*` function.

Dependencies:
- Readline and history APIs.
- Standard filesystem/process APIs: `stat`, `chdir`, `getcwd`, `system`.
- Uses `xmalloc` and `PARAMS` compatibility macros from Readline headers.

Integration role:
- Demonstrates command completion, history insertion, and command dispatch on top of `readline`.
- Serves as a tutorial for custom completers and simple REPL structure.

Risks:
- `com_list` and `com_view` shell out with `sprintf(syscom, ...)` and unsanitized user input.
- `syscom[1024]` can overflow on long arguments.
- `com_help` dereferences `*arg`; callers currently pass a non-null pointer, but the contract is loose.
- `remove_history` ownership patterns are not relevant here, but commands manipulating files are intentionally stubbed as “too dangerous”.

Study notes:
- Best file here for studying minimal completion integration.
- `stripwhite` and `execute_line` show the pre-`readline` parsing style used across older examples.

## `sources/binutils-gdb/readline/readline/examples/hist_erasedups.c`
Purpose: utility that loads a history file, removes duplicate entries, and writes it back.

Important symbols/configuration:
- CLI supports `-t` to enable `history_write_timestamps`.
- Core routine `hist_erasedups()` walks backward with `previous_history()` and removes earlier duplicates via `remove_history`.
- Duplicate test uses `STREQ`.

Dependencies:
- History library APIs: `read_history`, `write_history`, `using_history`, `previous_history`, `where_history`, `history_get`, `remove_history`, `history_base`, `history_offset`.
- POSIX `getopt`, environment variable `HISTFILE`.

Integration role:
- Example of non-interactive history-file maintenance using `libhistory` directly.

Risks:
- Removed `HIST_ENTRY *` objects are not freed after `remove_history`, so this tool likely leaks memory during execution.
- Return value `r` from `hist_erasedups()` is the final cursor/index state, not a count of removed entries.
- Time-stamp behavior depends entirely on the global `history_write_timestamps`.

Study notes:
- The backward outer traversal is important: it preserves the most recent duplicate and deletes older instances.
- `history_offset--` is manually adjusted after each removal to keep traversal stable.

## `sources/binutils-gdb/readline/readline/examples/hist_purgecmd.c`
Purpose: utility that removes exact-match or regex-matching history entries from a history file.

Important symbols/configuration:
- Flags: `-f filename`, `-r` for regex mode, `-t` for timestamp writing.
- `PURGE_REGEXP` selects `regcomp`/`regexec` matching.
- `hist_purgecmd(cmd, flags)` iterates the in-memory history list and calls `remove_history`.

Dependencies:
- `libhistory` plus POSIX regex APIs from `<regex.h>`.
- `getopt`, `HISTFILE` environment variable.

Integration role:
- Shows batch editing of the history list with either literal or pattern-based removal.

Risks:
- Like `hist_erasedups.c`, removed history entries are not freed.
- Regex compilation errors are reported per command-spec, but partial earlier mutations are not rolled back.
- `history_offset--` is manually maintained and must stay aligned with library expectations.

Study notes:
- Exact-match mode uses full-line equality only; no prefix/substring mode exists in visible code.
- Good reference for mixing `libhistory` list access with external filtering logic.

## `sources/binutils-gdb/readline/readline/examples/histexamp.c`
Purpose: interactive example for the history library without using `readline()`.

Important symbols/configuration:
- Loop reads with `fgets`, then calls `history_expand`.
- Commands:
  - `save` -> `write_history("history_file")`
  - `read` -> `read_history("history_file")`
  - `list` -> `history_list()` + `history_get_time()`
  - `delete N` -> `remove_history(which)`
- Uses `using_history()` before list/navigation operations.

Dependencies:
- `libhistory` only; no Readline editing API.
- Time formatting uses `strftime` and `localtime`.

Integration role:
- Demonstrates history expansion and persistence independent of interactive line editing.

Risks:
- `strncpy(line, expansion, sizeof(line) - 1)` does not explicitly append a terminating NUL.
- `remove_history(which)` appears to use the user-supplied number directly, while list display prints `i + history_base`; this may misalign numbering depending on `history_base`.
- Deletion path frees `entry->line` and `entry`, but not `entry->data` if present.

Study notes:
- Useful for understanding where `libhistory` stops and `libreadline` begins.
- `history_expand` result handling is the main API behavior to study here.

## `sources/binutils-gdb/readline/readline/examples/manexamp.c`
Purpose: documentation snippet file, not a complete standalone program.

Important symbols/configuration:
- `rl_gets()` emulates `gets()` using `readline("")` and `add_history`.
- `invert_case_line(count, key)` is a custom Readline command that modifies `rl_line_buffer` after `rl_modifying(start, end)`.

Dependencies:
- Includes `<readline/readline.h>`.
- Uses internal-ish helpers `_rl_uppercase_p`, `_rl_to_lower`, `_rl_lowercase_p`, `_rl_to_upper`.

Integration role:
- Serves as sample code for the manual rather than a production component.

Risks:
- The file is visibly incomplete/non-self-contained: `invert_case_line` has no declared return type, uses undeclared `direction`, and returns without a value.
- Because it reaches into `_rl_*` helpers, it is tied to Readline internals rather than just public API.

Study notes:
- Treat this as illustrative pseudocode embedded in C, not as a buildable example.
- The important conceptual point is `rl_modifying` before direct buffer edits.

## `sources/binutils-gdb/readline/readline/examples/readlinebuf.h`
Purpose: C++ `streambuf` wrapper that sources input lines via `readline()` and optional history recording.

Important symbols/configuration:
- Class `readlinebuf : public streambuf`.
- Constructor options: `prompt` and `history`.
- Core overrides: `showmanyc`, `xsgetn`, `underflow`, `uflow`, `pbackfail`.
- Internal state: `prompt_`, `history_`, `line_`, `low_`, `high_`.

Dependencies:
- C++ iostream/streambuf headers.
- Readline/history headers and heap APIs (`malloc`, `realloc`, `free`).

Integration role:
- Adapts line-oriented Readline input into stream semantics for C++ code.

Risks:
- `xsgetn` copies from `line_` instead of `line_ + low_`, so repeated reads will reread from the start of the buffer.
- No destructor is defined, so the last allocated `line_` is leaked.
- `pbackfail` mutates storage manually and does not update streambuf get pointers because it bypasses normal buffer management.
- Uses recursion in `xsgetn`, which is simple but not ideal for long chained reads.

Study notes:
- This is a wrapper with custom buffering logic, not a standard `setg`/`eback` implementation.
- The bug in `xsgetn` is the first thing to verify if behavior seems wrong.

## `sources/binutils-gdb/readline/readline/examples/rl-callbacktest.c`
Purpose: canonical callback-interface event loop example.

Important symbols/configuration:
- `rl_callback_handler_install(prompt, cb_linehandler)` installs the callback.
- Main loop uses `select` on `fileno(rl_instream)` and then `rl_callback_read_char()`.
- `sighandler` sets `sigwinch_received`; loop calls `rl_resize_terminal()` when needed.
- Exit is driven by EOF or input `"exit"`.

Dependencies:
- Readline callback API, history API, POSIX `select`, `signal`, `errno`.

Integration role:
- Demonstrates how to use Readline in an application-owned event loop with basic SIGWINCH handling.

Risks:
- Uses old `signal()` API and a non-`sig_atomic_t` global flag for signal communication.
- `extern int errno;` is legacy and unnecessary with modern headers.
- Loop handles only stdin readiness; no multiplexing example beyond the Readline fd.

Study notes:
- Simpler and cleaner than `excallback.c`; better first callback example.
- The explicit `rl_callback_handler_remove()` on exit is part of terminal cleanup.

## `sources/binutils-gdb/readline/readline/examples/rl-fgets.c`
Purpose: `LD_PRELOAD` interposer that redirects `fgets(stdin)` to `readline()` and adds configurable command completion/history.

Important symbols/configuration:
- Replaces `fgets` and forwards non-stdin calls to the real libc symbol via `dlsym(REAL_LIBC, "fgets")`.
- Env vars:
  - `FGETS_PROMPT`
  - `FGETS_COMMAND_FILE`
- Internal commands typed at the prompt:
  - `_fgets_reset_`
  - `_fgets_dump_`
  - `_fgets_debug_`
- Completion path: `my_fgets_completion` -> `my_fgets_generator` -> `my_fgets_lookup`.

Dependencies:
- Dynamic loader API `<dlfcn.h>`.
- Readline/history.
- Native `fgets` resolution through `RTLD_NEXT` or fallback handle.

Integration role:
- Adapts existing stdin-driven programs to Readline without source changes, assuming dynamic preloading works on the target platform.

Risks:
- `strcat(s, "\n")` after `strncpy(s, my_fgets_line, n-1)` can overflow or misbehave if the copied string filled the buffer and was not NUL-terminated.
- Global mutable state is process-wide and not thread-safe.
- The loop `for (my_fgets_line = 0; !my_fgets_line; my_fgets_line=readline(prompt)) ;` retries forever on `NULL`, so EOF on stdin does not propagate naturally.
- Does not call a matching Readline signal cleanup path after `rl_set_signals()`.

Study notes:
- Interesting for ABI/tooling research because it changes behavior purely through symbol interposition.
- Command-list caching is lazy and resettable via typed control commands.

## `sources/binutils-gdb/readline/readline/examples/rl-timeout.c`
Purpose: exercises Readline timeout facilities in both blocking and callback styles.

Important symbols/configuration:
- Global timeout configured by `rl_set_timeout(timeout_secs, timeout_usecs)`.
- Four demos:
  - `rltest_timeout_readline1`: checks `RL_STATE_TIMEOUT`
  - `rltest_timeout_readline2`: uses `rl_timeout_event_hook`
  - `rltest_timeout_callback1`: external `select` loop using `rl_timeout_remaining`
  - `rltest_timeout_callback2`: callback loop using `rl_timeout_event_hook`
- CLI parses subcommand plus optional floating timeout seconds.

Dependencies:
- Readline timeout/callback APIs and history.
- POSIX `select`, `errno`, `atof`.

Integration role:
- Small compatibility matrix for the newer timeout-related APIs.

Risks:
- `rl_timeout_event_hook` is assigned but never restored between modes; harmless here because the process runs one mode once.
- `callback2` spins entirely inside repeated `rl_callback_read_char()` calls, so its behavior depends on Readline’s internal timeout handling.
- No validation against negative or malformed subcommand strings beyond simple comparisons.

Study notes:
- Best file here for learning how timeout state can be observed externally versus handled inside Readline.
- `callback1` is the clearest example when integrating Readline into a larger poll/select loop.

## `sources/binutils-gdb/readline/readline/examples/rl.c`
Purpose: small CLI wrapper around `readline()` that supports custom prompt, input fd, default text, and fixed-length reads.

Important symbols/configuration:
- Options:
  - `-p prompt`
  - `-u unit` -> `rl_instream`
  - `-d default` -> `rl_startup_hook = set_deftext`
  - `-n nchars` -> `rl_num_chars_to_read`
- `set_deftext` inserts startup text with `rl_insert_text`.

Dependencies:
- Readline/history headers, `fstat`, `fdopen`, locale APIs, getopt.

Integration role:
- Minimal executable showing how public globals/hooks influence `readline()` behavior.

Risks:
- `fdopen` result is not checked for `NULL`.
- Memory returned by `readline()` is printed but not freed before exit.
- Numeric option parsing uses `atoi`, so malformed input is weakly validated.

Study notes:
- Good single-file reference for `rl_startup_hook` and `rl_num_chars_to_read`.
- The `-u` path shows Readline can read from a caller-supplied `FILE *`.

## `sources/binutils-gdb/readline/readline/examples/rlbasic.c`
Purpose: smallest possible interactive echo loop using `readline()`.

Important symbols/configuration:
- Infinite loop calls `readline(NULL)`, prints the input, exits on EOF or the literal `"exit"`.

Dependencies:
- Readline/history headers, though history is not actually used here.
- Locale setup when available.

Integration role:
- Bare minimum example of acquiring editable input lines from Readline.

Risks:
- If input equals `"exit"`, the loop breaks without freeing `input`.
- No prompt, no history, no error handling; it is purely demonstrative.

Study notes:
- Useful as the baseline before looking at richer examples like `rl.c` or `fileman.c`.

## `sources/binutils-gdb/readline/readline/examples/rlcat.c`
Purpose: hybrid `cat` clone that uses `readline()` for interactive tty input and falls back to stdio file copying otherwise.

Important symbols/configuration:
- Options:
  - `-v` show non-printing chars via `rl_untranslate_keyseq`
  - `-V` switch Readline editing mode to `vi`
  - `-E` switch back to `emacs`
  - `-N` force non-Readline path
- Interactive path binds `editing-mode` with `rl_variable_bind`.
- Non-interactive path uses `stdcat`/`fcopy`.

Dependencies:
- Readline/history plus stdio/file APIs.
- `posixstat.h`, `ctype`, locale support.

Integration role:
- Demonstrates conditional use of Readline only when stdin is a tty and no file arguments are present.

Risks:
- `while (temp = readline(""))` is old-style assignment-in-condition code; valid but easy to misread.
- Interactive loop adds history but never frees `temp`.
- `-v` rendering only special-cases non-printing ASCII, not general multibyte/non-ASCII display.

Study notes:
- The split between `readline` mode and plain `cat` mode is the main design point.
- `rl_variable_bind("editing-mode", ...)` is a compact example of runtime Readline variable configuration.

## `sources/binutils-gdb/readline/readline/examples/rlevent.c`
Purpose: blocking `readline()` example that uses `rl_event_hook` for periodic work while waiting for input.

Important symbols/configuration:
- Same option surface as `rl.c`: `-p`, `-u`, `-d`, `-n`.
- `event_hook()` prints `"ding!\n"` and sleeps one second.
- Sets `rl_event_hook = event_hook` before calling `readline(prompt)`.

Dependencies:
- Readline/history plus `sleep`, `fstat`, `fdopen`, locale APIs.

Integration role:
- Shows the simpler “hook during blocking readline” extension point as an alternative to the callback API.

Risks:
- Like `rl.c`, does not check `fdopen` and leaks the returned line on successful exit.
- `event_hook` writes to `stderr` and sleeps, so it visibly perturbs the interactive UX.
- Numeric parsing again uses `atoi`.

Study notes:
- Compare with `rl-callbacktest.c`: this file keeps `readline()` in control and injects work via a hook rather than an external event loop.

## `sources/binutils-gdb/readline/readline/examples/rlfe/Makefile.in`
Purpose: build script for the `rlfe` example subtree, but the visible content is heavily inherited from GNU `screen` build machinery.

Important symbols/configuration:
- Variables: `VERSION`, `SCREEN = screen-$(VERSION)`, `LIBS = -lreadline -lhistory @LIBS@`.
- Build target is `rlfe`, but install targets refer to `screen`, `$(SCREEN)`, `doc`, `patchlevel.h`, encoding files, and setuid installation steps.
- Generates derived files like `term.h`, `tty.c`, `kmapdef.c`.

Dependencies:
- Autoconf-generated `config.status` and `configure`.
- External tools: `awk`, `autoconf`, shell scripts `term.sh`, `tty.sh`.
- Links against Readline/history plus platform libs from `@LIBS@`.

Integration role:
- Appears to package a front-end/helper under the examples tree, but the make logic clearly embeds another project’s build/install model.

Risks:
- The script is internally inconsistent: target name `rlfe` vs install logic for `screen`.
- References many files not shown here (`patchlevel.h`, `doc`, `utf8encodings`, `screen`) and may not be usable as-is in isolation.
- Includes setuid/chown install steps, which are significant operational behavior.

Study notes:
- Treat this file as build-system archaeology: it is more informative about provenance than about clean example-building.
- The dependency section at the end is minimal and not enough to explain the broader referenced files.

## `sources/binutils-gdb/readline/readline/examples/rlfe/config.h.in`
Purpose: autoconf template header for the `rlfe` subtree; visibly adapted from GNU `screen`.

Important symbols/configuration:
- User-tunable PTY/security macros: `PTYMODE`, `PTYGROUP`, `PTYROFS`, `LOCKPTY`.
- Many platform capability defines: `POSIX`, `TERMIO`, `TERMINFO`, `HAVE_OPENPTY`, `HAVE_GETPT`, `HAVE_SVR4_PTYS`, `HAVE_VSNPRINTF`, `HAVE_SETLOCALE`, `USEMEMMOVE`, etc.
- Signal/process behavior knobs: `SIGVOID`, `USESIGSET`, `SYSVSIGS`, `BSDWAIT`.
- Hard-coded `#define USEVARARGS` appears near the bottom in addition to the earlier `#undef USEVARARGS`.

Dependencies:
- Filled by `configure`; this file itself is only a template.
- Intended to govern low-level PTY, terminal, signal, and libc portability.

Integration role:
- Encodes the portability surface for the `rlfe` subtree and any reused screen-derived code.

Risks:
- The number of legacy platform switches is large, so configuration correctness is critical.
- The duplicated treatment of `USEVARARGS` (`#undef` earlier, `#define` later) is easy to miss when reasoning about generated headers.
- Because it is screen-derived, some knobs may be broader than what a small Readline front-end actually needs.

Study notes:
- This file matters mostly for platform/ABI behavior, not algorithmic logic.
- If studying `rlfe`, read this as a capability map and provenance clue rather than application logic.
