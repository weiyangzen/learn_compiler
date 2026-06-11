## `sources/binutils-gdb/gdb/completer.c`
Purpose: GDB’s core command-line completion engine. It bridges GDB-specific parsing with readline, builds completion candidates, computes the lowest common denominator (common prefix), formats results, and also reimplements match-list display so CLI/TUI can share it.

Important symbols/configuration:
- `completion_tracker` stores unique candidates in a hash table, tracks custom word boundaries, quote behavior, LCD state, and whether whitespace should be auto-appended.
- `completion_result` packages the final `char **` match list in readline layout.
- Readline hook entry points: `gdb_completion_word_break_characters`, `gdb_rl_attempted_completion_function`, plus `INIT_GDB_FILE (completer)` wiring.
- Completion families: `filename_maybe_quoted_completer`, `deprecated_filename_completer`, `location_completer`, `expression_completer`, `symbol_completer`, `command_completer`, `signal_completer`, `reg_or_group_completer`.
- Two-phase flow via `complete_line_internal_reason`: `handle_brkchars` decides break chars or custom word point; `handle_completions` generates matches.
- Global knobs/state: `max_completions`, `current_completion`, readline globals such as `rl_completer_word_break_characters`, `rl_completer_quote_characters`, `rl_filename_*`.

Dependencies and integration:
- Deeply coupled to GDB internals: command decoding (`lookup_cmd_1`, `cmd_list_element`), language word breaks, expression parsing, linespec completion, symbol/source-file collection, register groups, target architecture, user registers.
- Deeply coupled to readline APIs and global mutable state.
- Uses GDB allocation/error machinery (`xmalloc`, `gdb_exception`, `throw_error`, `htab_*`).

Integration role:
- Central dispatcher for nearly all CLI completion.
- Handles filename quoting/dequoting, special location syntax, nested command completion, and display/paging of large completion lists.
- The `complete` API exposes the same machinery to non-readline callers like the `complete` command.

Risks:
- Heavy reliance on global readline state and `current_completion` makes the design non-reentrant and effectively single-completion-at-a-time.
- Quote and custom-word-point paths are subtle; behavior differs between readline-driven completion and the `complete` command.
- `max_completions` truncation is intentional but can hide valid matches.
- Filename/location parsing has many special cases; platform-conditional path behavior can regress easily.

Study notes:
- Best trace: `complete` or readline hook -> `completion_find_completion_word` / `complete_line_internal` -> specific completer -> `completion_tracker::build_completion_result`.
- Important concept: candidates can have a display name and a different LCD string, avoiding bad prefix replacement for qualified symbols.
- The bottom half of the file is mostly readline match-list display logic copied/adapted for GDB’s CLI/TUI abstraction.

## `sources/binutils-gdb/gdb/completer.h`
Purpose: Public interface and core data structures for GDB completion.

Important symbols/configuration:
- `match_list_displayer`: abstraction layer for rendering completion lists in CLI/TUI.
- `completion_match`, `completion_match_for_lcd`, `completion_match_result`: helper objects for symbol-matching code to return display matches and LCD-specific matches.
- `completion_result`: owns the readline-style `char **` result plus formatting behavior for the `complete` command.
- `completion_tracker`: mutable builder for deduping matches, tracking LCD, quote handling, custom word points, and display formatting.
- Exported helpers: `make_completion_match_str`, `complete`, `complete_line`, `advance_to_*_complete_word_point`, `skip_over_slash_fmt`.
- Exported completers: filename, expression, location, symbol, command, signal, register/reggroup.

Dependencies and integration:
- Depends on `gdb-hashtab.h` and `command.h`.
- Exposes interfaces intended to be used by other GDB subsystems such as linespec and symbol completion.

Integration role:
- Defines the contract between command-specific completers and the shared completion engine.
- Encodes ownership rules: completion strings are malloc-managed because readline frees them.

Risks:
- `completion_match_for_lcd` stores raw pointers into transient storage; callers must respect the “valid for one match sequence” lifetime.
- `completion_tracker::add_completion` can throw once `max_completions` is reached.
- Custom word point completers must obey the two-phase protocol or readline integration breaks.

Study notes:
- The most important abstraction is that “completion text shown to the user” and “string used to compute common prefix” are intentionally separable.
- `completion_result::match_format_func_t` exists specifically so `complete` command output can differ from raw readline insertion behavior.

## `sources/binutils-gdb/gdb/config.in`
Purpose: autoheader-generated template for GDB’s configure-time feature macros.

Important symbols/configuration:
- Capability toggles for libraries/features: `HAVE_READLINE_READLINE_H`, `HAVE_LIBCURSES`, `HAVE_PYTHON`, `HAVE_GUILE`, `HAVE_LIBDEBUGINFOD`, `ENABLE_LIBCTF`, `HAVE_ZSTD`, `HAVE_LIBLZMA`.
- Host/ABI/platform shape: `USE_WIN32API`, `WORDS_BIGENDIAN`, `GDB_OSABI_DEFAULT`, `DEFAULT_BFD_ARCH`, `DEFAULT_BFD_VEC`.
- Install/runtime path configuration: `AUTO_LOAD_DIR`, `DEBUGDIR`, `GDB_DATADIR`, `JIT_READER_DIR`, `SYSTEM_GDBINIT_DIR`, relocation flags.
- Toolchain/runtime traits: `HAVE_CXX17`, `CXX_STD_THREAD`, many `HAVE_*` header/function/type probes.
- Native debugging types/macros: `PTRACE_TYPE_*`, thread_db feature flags, procfs register-set probes.

Dependencies and integration:
- Produced from `configure.ac`; consumed throughout GDB via generated `config.h`.
- Many low-level source files will compile different code paths based on these macros.

Integration role:
- This is the central build-time compatibility contract for host OS, libraries, filesystem behavior, and optional subsystems.

Risks:
- Template only; values are undefined here. Analysis must treat it as a declaration surface, not an active configuration.
- Small macro changes can affect large cross-platform areas, especially filesystem, ptrace, and localization behavior.

Study notes:
- For this work item, the most relevant macro family is the platform/filesystem/readline probe set that influences completion and DJGPP paths.

## `sources/binutils-gdb/gdb/config/djgpp/config.sed`
Purpose: sed script that rewrites generated configure scripts and Makefile substitutions for DJGPP/DOS constraints.

Important symbols/configuration:
- Renames files for 8.3 compliance: `gdb.c++ -> gdb.cxx`, `config.h.in -> config.h-in`, `.gdbinit -> gdb.ini`, `.info* -> .inf*`.
- Replaces symlinks with copies: `ln -s -> cp -p`.
- Forces `PATH_SEPARATOR=';'`.
- Rewrites path separators and temp-file suffixes in Makefiles.
- Injects cache results for `langinfo`/`CODESET` support and prevents `config.status` sed splitting.

Dependencies and integration:
- Consumed by `djconfig.sh` to rewrite `configure` scripts before running them.
- Assumes autoconf-generated shell/configure structure and specific text patterns.

Integration role:
- Compatibility shim translating upstream Unix-oriented build logic into DOS-friendly behavior.

Risks:
- Fragile text-patching approach: depends on exact configure/generated-script shapes.
- Sed commands are order-sensitive; comments explicitly warn that some substitutions can loop without `t`.
- Broad regexes for filenames and paths may be hard to maintain as upstream configure output evolves.

Study notes:
- This file is not generic config data; it is an invasive post-processing layer for generated build artifacts.

## `sources/binutils-gdb/gdb/config/djgpp/djcheck.sh`
Purpose: simple DJGPP-specific test runner for GDB executable output comparison.

Important symbols/configuration:
- `GDB=${ORIGDIR}/../gdb.exe`.
- Recurses through subdirectories from `find`.
- For each `*.out`, feeds `${base}.in` into GDB, normalizes volatile output with `sed`, writes `${base}.tst`, and diffs against expected output.
- Special-cases `dbx.out` to pass `-dbx`.

Dependencies and integration:
- Depends on DOS build artifact `gdb.exe`.
- Uses shell tools: `find`, `basename`, `sed`, `diff`, `rm`.
- Assumes test directories contain paired `.in` and `.out` files.

Integration role:
- Lightweight regression harness for DOS-hosted builds where the full normal test workflow may not be used.

Risks:
- Very output-format-sensitive; the sed normalization only handles a few variable fields.
- Unquoted shell variables/paths make whitespace-sensitive environments risky.
- Uses `find $ORIGDIR -type d ! -ipath $ORIGDIR`, which assumes path syntax and shell behavior compatible with the expected DJGPP environment.

Study notes:
- This is a legacy script-style smoke/regression runner, not DejaGnu-level testing.

## `sources/binutils-gdb/gdb/config/djgpp/djconfig.sh`
Purpose: wrapper around top-level `configure` that rewrites source/build scripts and sets environment for building GDB under DJGPP.

Important symbols/configuration:
- Requires explicit `srcdir` as first argument.
- Verifies unpacking by checking sentinel files like `bfd/ChangeLog.0203`, `gdb/ChangeLog.002`, `readline/config.h-in`.
- Uses `config.sed` to rewrite every relevant `configure` script under the source tree.
- Exports DJGPP-specific tool settings: `CONFIG_SHELL`, `CC=gcc`, `CXX=gpp`, `PATH_SEPARATOR=';'`, `am_cv_exeext=.exe`, `lt_cv_sys_max_cmd_len=12288`, `DEPDIR=_deps`.
- Forces DOS text formatting for `ltmain.sh` via `utod`.
- Runs `configure` with `--disable-shared --disable-nls`.

Dependencies and integration:
- Depends on DJGPP environment variables/filesystem conventions, `/dev/env/DJDIR/bin/find`, `update`, `utod`, bash `.exe`.
- Consumes `config/djgpp/config.sed`.

Integration role:
- Main orchestration script that makes upstream GDB’s autoconf build usable on DOS.

Risks:
- Strong assumptions about DJGPP tooling layout and historical filename mangling.
- Unquoted variables/path handling can break in unusual directories.
- Build system rewriting is invasive and may drift from newer autoconf output.

Study notes:
- The script mixes source-tree repair, environment bootstrapping, and actual configure invocation; it is both a compatibility patcher and a launcher.

## `sources/binutils-gdb/gdb/config/djgpp/langinfo.h`
Purpose: DJGPP compatibility header providing a minimal `langinfo.h` surface.

Important symbols/configuration:
- Includes local/compatible `<nl_types.h>`.
- Defines enum values `CODESET` and `_NL_NUM`.
- Declares `char *nl_langinfo (nl_item);`.

Dependencies and integration:
- Intended for platforms lacking native `langinfo.h`.
- Works with the companion DJGPP `nl_types.h`.
- Tied to the build-system cache injection in `config.sed` that pretends `langinfo`/`CODESET` support exists.

Integration role:
- Allows GDB code that queries locale codesets to compile on DJGPP using a shim implementation elsewhere.

Risks:
- Only exposes a tiny subset of standard `langinfo.h`; any code needing more than `CODESET` would not be satisfied by this header alone.
- `#define CODESET CODESET` is a no-op preservation pattern, but unusual-looking.

Study notes:
- This is a compatibility declaration header, not the implementation.

## `sources/binutils-gdb/gdb/config/djgpp/nl_types.h`
Purpose: minimal DJGPP compatibility definition for `nl_item`.

Important symbols/configuration:
- `typedef int nl_item;`

Dependencies and integration:
- Included by `config/djgpp/langinfo.h`.
- Exists because DJGPP apparently lacks the native `<nl_types.h>` expected by `nl_langinfo` consumers.

Integration role:
- Smallest possible type shim to support the locale compatibility layer.

Risks:
- Minimal surface area; insufficient if code later expects fuller POSIX message-catalog APIs from `nl_types.h`.

Study notes:
- This file is purely a type stub.

## `sources/binutils-gdb/gdb/config/i386/nm-x86-gnu.h`
Purpose: native-target definitions for Intel x86 GNU/Hurd thread state handling.

Important symbols/configuration:
- `THREAD_STATE_FLAVOR` set to `i386_REGS_SEGS_STATE`.
- `THREAD_STATE_SIZE` set to `i386_THREAD_STATE_COUNT`.
- `THREAD_STATE_SET_TRACED(state)` and `THREAD_STATE_CLEAR_TRACED(state)` manipulate the processor trace flag (`0x100`) in `rfl` on `__x86_64__`, otherwise `efl`.

Dependencies and integration:
- Assumes Mach/Hurd thread-state structures and constants such as `struct i386_thread_state`.
- Used by native debugging code that needs to toggle single-step state.

Integration role:
- Encapsulates target-specific ABI details for enabling/disabling trap tracing.

Risks:
- Macro-based field access is type-fragile and depends on exact thread-state layout.
- `CLEAR` macro returns `1` after mutation; callers must know it is expression-like, not statement-like.

Study notes:
- The only visible behavior here is “set/clear trace bit in native thread state,” specialized by word size.

## `sources/binutils-gdb/gdb/config/nm-linux.h`
Purpose: Linux native-target type mapping for register sets.

Important symbols/configuration:
- `GDB_GREGSET_T` -> `elf_gregset_t`
- `GDB_FPREGSET_T` -> `elf_fpregset_t`

Dependencies and integration:
- Assumes Linux/procfs or related native interfaces expose ELF-flavored register-set typedefs.
- Used by native Linux code that wants generic names for host register blobs.

Integration role:
- Thin portability alias layer letting common code refer to GDB-native register set types.

Risks:
- Depends on matching system headers/types being available under the chosen build configuration.

Study notes:
- This file is intentionally tiny; the important point is the preference for ELF register-set typedefs over generic ones.

## `sources/binutils-gdb/gdb/config/sparc/nm-sol2.h`
Purpose: Solaris/SPARC native-target register-set type mapping.

Important symbols/configuration:
- `GDB_GREGSET_T` -> `prgregset_t`
- `GDB_FPREGSET_T` -> `prfpregset_t`

Dependencies and integration:
- Assumes Solaris procfs register-set typedefs.
- Used by SPARC Solaris native debugging code needing abstract register-set names.

Integration role:
- Another target-specific alias layer, analogous to `nm-linux.h` but for Solaris procfs ABI types.

Risks:
- Entirely dependent on Solaris header/type availability and exact procfs ABI definitions.

Study notes:
- Compare with `nm-linux.h`: same abstraction goal, different host ABI backing types.
