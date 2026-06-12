# Research: sources/gcc/fixincludes/fixfixes.c

## Purpose
`sources/gcc/fixincludes/fixfixes.c` implements the custom C-side transformation procedures used by GCC `fixincludes` when pattern-driven shell or sed rewrites are insufficient. It reads header text, decides whether a named fix applies, and emits rewritten content to standard output. In two-process mode it also provides the standalone `applyfix` executable entry point.

## Important APIs/Data Structures
- `tFixDesc`, `tTestDesc`, and related support types come from `fixlib.h` and, when `SEPARATE_FIX_PROC` is enabled, `fixincl.x`. They carry fix metadata, test descriptions, patch arguments, and the global `fixDescList`.
- `fix_entry_t` maps string fix names to function pointers of type `t_fix_proc`. The `FIXUP_TABLE` macro registers the supported procedures: `char_macro_def_fix`, `char_macro_use_fix`, `format_fix`, `machine_name_fix`, `wrap_fix`, and `gnu_type_fix`.
- Regex matching is central. The file uses `regex_t`, `regmatch_t`, `compile_re`, and `xregexec` to locate candidate text segments.
- `apply_fix` is the exported dispatcher. `main` exists only under `SEPARATE_FIX_PROC` and turns the library logic into a separate process that reopens input/output files safely and atomically.

## Control Flow
- The file begins with local helpers. `emit_gnu_type` converts regex matches into guarded typedef blocks for GNU internal types. `format_write` expands `%n` placeholders from regex capture groups into formatted output. `check_has_inc` prevents false positives for identifiers appearing inside `__has_include(...)`.
- `format_fix` selects a replacement format string from `patch_args[1]`, resolves the search regex either from `patch_args[2]` or the first `TT_EGREP` test, then repeatedly rewrites all matches and streams unmatched text through unchanged.
- `char_macro_use_fix` scans object-like macro definitions and rewrites `_IO(T, 12)`-style uses into character-literal form such as `_IO('T', 12)` when a configured ioctl macro stem is detected.
- `char_macro_def_fix` performs the inverse structural cleanup inside macro definitions, removing quotes around a single-letter macro argument when the macro body encodes the older non-standard pattern.
- `machine_name_fix` finds problematic `#if`/`#ifdef` machine-name macros that are not in the reserved namespace, skips cases already guarded by double-underscore forms, avoids matches inside `__has_include(...)`, and rewrites raw names into `__NAME__` forms.
- `wrap_fix` optionally wraps a file in an include guard derived from both file name and fix name, unless the file starts with a `__need_` pattern that explicitly disables wrapping. It can also prepend and append text from `patch_args[1]` and `patch_args[2]`.
- `gnu_type_fix` locates typedef patterns for GNU standard types and emits idempotent guarded typedef replacements through `emit_gnu_type`.
- `apply_fix` looks up the selected fix by name from `patch_args[0]`, loads all stdin data through `load_file_data(stdin)`, and dispatches to the matching fix procedure.
- In two-process builds, `main` validates the numeric fix index, opens the source file as stdin, writes to a temporary sibling output file, calls `apply_fix`, then renames the temporary file over the destination. That avoids in-place clobbering and handles DOS 8.3 path quirks with special temporary-name logic.

## Dependencies
- Depends heavily on `fixlib.h` utilities and macros such as `compile_re`, `xregexec`, `load_file_data`, `initialize_opts`, `XNEWVEC`, `EXIT_BROKEN`, character-class helpers, and the `fixDescList` metadata generated elsewhere in fixincludes.
- Uses POSIX regex interfaces plus libc helpers like `strcmp`, `strlen`, `strchr`, `strncmp`, `memcpy`, `memmem`, `memchr`, `fprintf`, `fwrite`, `fputs`, `printf`, `freopen`, `rename`, `unlink`, `basename`, `pathconf`, and `strtol`.
- Build-time behavior depends on `SEPARATE_FIX_PROC` from configure, which controls whether the standalone process entry point is compiled.

## Integration Points
- Registered fix names must stay synchronized with `inclhack.def` and the broader `fixincl.c` machinery; the header comments explicitly call out that the routines must work closely with that pipeline.
- `patch_args` and `p_test_desc` are populated externally by generated fix metadata, so each function assumes a particular argument layout decided outside this file.
- The one-process and two-process execution strategies bridge directly to the `TARGET` selection made in `configure.ac`/`configure`.
- Output is streamed to stdout rather than returned, which matches the surrounding `fixincludes` pipeline that composes file transforms through pipes or temporary files.

## Risks
- The fix functions are tightly coupled to external metadata conventions. A mismatch between `patch_args`, test descriptors, and function expectations usually terminates the process with `EXIT_BROKEN`.
- Most transformations are regex- and text-scan-based rather than parse-tree-based, so unusual formatting, comments, or macro edge cases can produce false positives or missed rewrites.
- `machine_name_fix` intentionally uses heuristics to avoid excessive complexity; for example, it assumes no `)` inside `__has_include` header names and ignores comment-aware parsing on preprocessor lines.
- The output model is write-only streaming. Once bytes are emitted, later logic cannot retract them, so off-by-one scan bugs can corrupt headers.

## Test/Build Signals
- The file’s top comment documents explicit invariants expected by the surrounding `fixincl.c` framework, which is a strong signal that interface compatibility matters more than local elegance.
- `main` only exists under `SEPARATE_FIX_PROC`, confirming that build configuration controls whether tests should expect an `applyfix` executable.
- Error handling consistently writes to stderr and exits nonzero on contract violations, which makes failed fix metadata or broken regex assumptions visible in build logs.
