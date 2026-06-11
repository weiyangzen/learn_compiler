## `sources/systemtap/parse.cxx`
- Purpose: core recursive-descent parser and lexer for SystemTap scripts, plus two preprocessing layers: macro expansion (`@define`, `@foo(...)`) and conditional preprocessing (`%(... %? ... %: ... %)`).
- Important symbols: `lexer`, `parser`, top-level `parse*()` entry points, `eval_pp_conditional()`, `parse_all()`, `parser_completion_state` plumbing, and many `parse_*` nonterminals building AST nodes such as `probe`, `functiondecl`, `vardecl`, `statement`, and expression subclasses from `staptree.h`.
- Configuration/version gates: `pf_*` flags alter privilege/error/compatibility behavior; `lexer::has_version()` and explicit checks gate keywords/operators like `private`, `@const`, `@variance`, `@kregister`, `@kderef`, and ternary associativity changes. `HAVE_LANGUAGE_SERVER_SUPPORT` adds completion-state handoff on parse errors.
- Dependencies: tightly coupled to `staptree.h`, `session.h`, `stringtable.h`, `staputil.h`; uses `fnmatch`, `strverscmp`, `strtoull/strtoll`, and Boost.Asio `thread_pool/post` for multi-file parsing.
- Integration role: this is the front end that turns script text into `stapfile`/AST objects, resolves command-line argument substitutions, records source locations/token chains for diagnostics, and populates session-scoped library macros and warnings.
- Risks: ownership is entirely manual (`new`/`delete` on tokens, macros, AST helpers), making leak/dangling behavior easy to introduce; `parse_all()` comments claim per-thread session copies, but the code actually shares one `systemtap_session` guarded only around selected mutations, so thread-safety depends on disciplined lock coverage; macro/preprocessor behavior is intentionally permissive for unknown `@words`, which can hide mistakes until later phases.
- Study notes: useful seams are `scan_pp1()` for macro expansion, `scan_pp()` for conditional inclusion, `parse_probe()/parse_functiondecl()/parse_expression()` for grammar entry points, and `parse_target_symbol_components()` for DWARF-style `$var`/`@cast` access syntax.

## `sources/systemtap/parse.h`
- Purpose: public parser interface and token/location data model shared with the rest of SystemTap.
- Important symbols: `source_loc`, `token`, `token_type`, `token_junk_type`, `parse_context`, `macrodecl`, `parser_completion_state`, `parse_flag`, and exported entry points `parse()`, `parse_library_macros()`, `parse_synthetic_probe()`, `parse_all()`.
- Dependencies: includes `staptree.h` for AST types such as `probe_point` and `stringtable.h` for `interned_string`; forward-declares `systemtap_session`, `stapfile`, and `probe`.
- Integration role: defines the ABI between lexer/parser implementation and callers, especially error-reporting metadata (`token::adjust_location`, `junk_message`) and language-server completion state.
- Risks: `token` copies preserve raw `chain` pointers, so lifetime is external; `parser_completion_state` stores raw AST/token pointers that outlive parser execution only if upstream ownership remains valid.
- Study notes: `privilege.h` comments about stable bit encodings have an analogue here in parser-facing enums and flags; downstream code likely treats these enums as protocol-like state.

## `sources/systemtap/po/Makefile.in.in`
- Purpose: GNU gettext template makefile driving `.po`/`.gmo` generation, update, install, dist, and cleanup for translations.
- Important configuration: `GETTEXT_MACRO_VERSION = 0.19`, tool variables (`MSGFMT`, `GMSGFMT`, `XGETTEXT`, `MSGMERGE`), `POFILES/GMOFILES/CATALOGS`, and `stamp-po` timestamp logic that avoids repeated translator churn.
- Dependencies: standard gettext/autoconf substitutions plus `POTFILES.in`, `Makevars`, `remove-potcdate.sed`, `config.status`, and `install_sh`.
- Integration role: converts source-message inventory into installable locale catalogs under `$(localedir)/<lang>/LC_MESSAGES/$(DOMAIN).mo`, and rebuilds `$(DOMAIN).pot` only when explicitly needed.
- Risks: heavy shell logic is version-sensitive (`xgettext`/`msgmerge` compatibility branches), path handling is subtle, and install rules mutate locale-category symlink trees in place.
- Study notes: the file is generic infrastructure, not project-specific logic; project-specific extraction scope comes from `POTFILES.in` and `Makevars`.

## `sources/systemtap/po/POTFILES.in`
- Purpose: gettext extraction manifest enumerating project source files whose translatable strings should feed the POT catalog.
- Important content: includes parser files (`parse.cxx`, `parse.h`), runtime pieces (`staprun/*`), translator/elaborator code, tests, and helper utilities.
- Dependencies: consumed by gettext build rules in `po/Makefile.in.in` via `xgettext --files-from`.
- Integration role: defines the localization surface area; adding/removing files here directly changes which `_()`/`_F()` strings enter catalogs.
- Risks: omission silently drops strings from translation updates; inclusion of generated or non-message-heavy files increases churn/noise for translators.
- Study notes: this file is a quick map of user-facing subsystems because it lists nearly every source expected to emit translatable diagnostics.

## `sources/systemtap/po/boldquot.sed`
- Purpose: sed filter that rewrites ASCII quote styles into typographic quotes and injects ANSI bold escapes around quoted segments.
- Important transforms: `"` → `“…”`, backtick/apostrophe quoting → `‘…’`, then adds `\x1b[1m`/`\x1b[0m` around opening/closing smart quotes.
- Dependencies: plain `sed`; assumes terminal consumers interpret embedded escape sequences.
- Integration role: likely used by localization/message-display tooling to prettify emphasized quoted text in terminal output.
- Risks: regexes are simplistic and quote-context-sensitive; embedded ESC codes make output unsuitable for non-terminal consumers and can interfere with further text processing.
- Study notes: compare with `quot.sed` to separate pure quote normalization from bold styling.

## `sources/systemtap/po/quot.sed`
- Purpose: quote-normalization companion to `boldquot.sed` without ANSI styling.
- Important transforms: same smart-quote substitutions for double quotes and backtick/apostrophe forms, plus cleanup of empty smart quotes back to `""`.
- Dependencies: plain `sed`.
- Integration role: likely used where typographic quoting is wanted but terminal bolding is not.
- Risks: same heuristic parsing limitations as `boldquot.sed`; may mis-handle nested or already-transformed quotes.
- Study notes: safest to view as presentation-layer postprocessing, not semantic parsing.

## `sources/systemtap/privilege.cxx`
- Purpose: computes and names the current user’s SystemTap privilege level from UID/group membership.
- Important symbols: `pr_name()`, `pr_contains()`, `get_privilege_credentials()`, static cache `stp_privilege`.
- Dependencies: `unistd.h`/`sys/types.h` for `getuid/getegid/getgroups`, `staputil.h` for `get_gid()` and translated output, `privilege.h` for privilege bit definitions.
- Integration role: central runtime authorization helper; parser code also consults privilege state for gated operators and embedded code.
- Risks: cached result is process-global and never refreshed after first call; behavior assumes group names `stapdev`, `stapsys`, `stapusr` exist and encode hierarchy; error path only reports inability to read groups, then falls back to whatever partial privilege was set.
- Study notes: privilege inheritance is hierarchical by OR-ing broader sets when higher groups are present (`stapdev` implies `stapsys` and `stapusr`).

## `sources/systemtap/privilege.h`
- Purpose: defines the stable privilege bitmask ABI and C/C++ callable privilege helpers.
- Important symbols/configuration: `privilege_t` enum values (`pr_none`, `pr_unknown`, `pr_stapusr`, `pr_stapsys`, `pr_stapdev`), predefined masks (`pr_privileged`, `pr_all`), and `STAP_PRIVILEGE_SECTION`.
- Dependencies: none beyond C/C++ linkage wrappers.
- Integration role: shared contract for embedding required privilege level into generated modules and for querying current credentials.
- Risks: comments explicitly say values must never change because generated modules encode them; any reorder/reuse is ABI-breaking.
- Study notes: `pr_unknown` is a real bit value, not just sentinel state, so callers must distinguish it from actual privilege sets.

## `sources/systemtap/python/HelperSDT/_HelperSDT.c`
- Purpose: CPython extension that bridges Python tracing events to SystemTap SDT probes.
- Important symbols: `trace_callback()`, `HelperSDT_methods`, module init (`PyInit__HelperSDT`/`init_HelperSDT`), provider names `HelperSDT2`/`HelperSDT3`, and `STAP_PROBE*` call sites for `PyTrace_CALL/EXCEPTION/LINE/RETURN` and `Init`.
- Dependencies: Python C API, `<sys/sdt.h>`, and a large set of Python internal/object headers; contains Python-version-specific dummy type instances and hand-copied internal structs, especially for Python 3.11 frame/dict internals.
- Integration role: emitted probes carry `module_name`, `key`, `frame_obj`, and `arg_obj`, allowing the rest of SystemTap’s Python tapset machinery to observe interpreter events with stable symbolic anchors in the shared library.
- Risks: this file is tightly bound to CPython internal layouts; the 3.11 support block copies private structures and includes `<python3.11/Python.h>`, so minor-version drift can break debug assumptions or compilation. Returning `NULL` on unknown trace events without setting an exception is also fragile for Python C API conventions.
- Study notes: the dummy globals are intentional debuginfo anchors so tapset helpers can resolve Python runtime layouts from this helper library instead of `libpython*`.

## `sources/systemtap/python/HelperSDT/__init__.py`
- Purpose: Python-side dispatcher that loads breakpoint descriptions, installs `sys.settrace`, matches runtime events, and forwards them into `_HelperSDT.trace_callback()`.
- Important symbols: `_Breakpoint`, `_BreakpointList`, `Dispatcher`, `run()`. Breakpoints are indexed by `(file, function, line)` or `(file, function)` depending on call/return mode; flags decode `0x2` as call and `0x1` as return.
- Dependencies: standard `cmd`, `os.path`, `sys`; relative import behavior differs for Python 2 vs 3; requires `/proc/systemtap/<module>/_stp_python{2,3}_probes`.
- Integration role: this is the user-space runtime loaded around traced Python programs, translating kernel-provided breakpoint metadata into trace-hook decisions and C-extension probe emissions.
- Risks: `run()` executes target source via `exec(compile(open(...).read(), ...))` without explicit file closing; `__main__.__dict__.clear()` is invasive; tracing every line/call/return can be expensive. Error handling is mostly `stderr + sys.exit(1)`.
- Study notes: matching normalizes filenames to absolute paths and trims qualified function names to their final component when breakpoints are registered.

## `sources/systemtap/python/HelperSDT/__main__.py`
- Purpose: package entry point so `python -m HelperSDT` executes the helper runtime.
- Important symbols: only the `if __name__ == '__main__': import HelperSDT; HelperSDT.run()` shim.
- Dependencies: package importability of `HelperSDT`.
- Integration role: thin launcher for the tracing wrapper.
- Risks: none beyond import-time/package-layout assumptions.
- Study notes: behavior is intentionally minimal; real logic lives in `HelperSDT.__init__.py`.

## `sources/systemtap/python/Makefile.am`
- Purpose: Automake source for building/installing Python probe support.
- Important configuration: `AUTOMAKE_OPTIONS = subdir-objects`, absolute `AM_CPPFLAGS` into `../includes` and generated syscall headers, conditional blocks on `HAVE_PYTHON_PROBES`, `HAVE_PYTHON2_PROBES`, `HAVE_PYTHON3_PROBES`.
- Dependencies: invokes `setup.py build/install` from `$(srcdir)` and uses separate `py2build`/`py3build` directories via `readlink -f $(builddir)`.
- Integration role: plugs Python helper packaging into the autotools build, while also installing `stap-resolve-module-function.py` as data under `$(pkglibexecdir)/python`.
- Risks: rebuilds during install rather than reusing prior artifacts; depends on `readlink -f`, setuptools command-line behavior, and mixed Python 2/3 environments.
- Study notes: comments explain why the resolver script is installed as data rather than byte-compiled Python module.

## `sources/systemtap/python/Makefile.in`
- Purpose: generated automake output corresponding to `python/Makefile.am`.
- Important content: expands configure substitutions, install/uninstall rules for `pkglibexecpython_DATA/PYTHON`, conditional `all-local`, `install-exec-local`, and `clean-local` rules, plus full autotools scaffolding.
- Dependencies: `config.status`, automake-generated helpers, configure-time variables for Python interpreters and feature toggles.
- Integration role: concrete build artifact used by end users/build systems after configuration.
- Risks: generated file should not be hand-edited; logic duplicates `Makefile.am` behavior and inherits its portability issues.
- Study notes: useful mainly to verify how automake resolved conditionals and install paths in a configured tree.

## `sources/systemtap/python/setup.py`
- Purpose: setuptools build definition for the `HelperSDT` Python package and its `_HelperSDT` extension module.
- Important symbols: custom `EggInfoCommand` and `InstallEggInfoCommand` redirect egg metadata into the build directory for VPATH builds; `Extension("HelperSDT._HelperSDT", ["HelperSDT/_HelperSDT.c"])`.
- Dependencies: `setuptools`, standard setuptools command classes, filesystem path handling via `os`.
- Integration role: this is the build backend invoked from autotools make rules to compile/install the Python helper package.
- Risks: assumes setuptools command internals (`distribution.command_obj["build"]`) and legacy egg-info/install flows; no explicit include/library dirs are declared here, so it relies on `CFLAGS` injected by make.
- Study notes: the VPATH-specific egg-info relocation is the main custom behavior; otherwise packaging metadata is straightforward.

## `sources/systemtap/python/stap-resolve-module-function.py`
- Purpose: resolves SystemTap Python probe patterns into concrete `module function@file:line` targets by searching Python source files and walking their ASTs without importing them.
- Important symbols: `_find_wildcarded_modules()`, `_parse_function_pattern()`, `resolve_patterns()`, `_AstWalker`, `_ModuleInfo`, wildcard helpers `_stapre_escape()` and `_stapre_name_has_wildcard()`.
- Dependencies: `ast`, deprecated `imp`, `glob`, `os.path`, `re`, `sys`, `warnings`; relies on `sys.path` search semantics and source-only modules (`imp.PY_SOURCE`).
- Integration role: translator-side helper for Python probes, turning user patterns with module/function/file/line wildcards into a normalized list of breakpoint specs.
- Risks: uses deprecated `imp`; line-range logic appears fragile/buggy as written (`low += lines[0]` on strings, comparisons against raw strings/ints), and some range tests look inverted (`if dash:` treats `-1` truthily). It ignores C extensions/builtins and only handles `.py` sources.
- Study notes: AST walking records class-qualified function names and line numbers without executing target code, which is the key safety/property distinction from import-based discovery.
