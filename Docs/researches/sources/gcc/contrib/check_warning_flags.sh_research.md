# Research: sources/gcc/contrib/check_warning_flags.sh

## Purpose
Checks consistency between documented warning options in GCC Texinfo manuals and warning options actually accepted by a compiler specified through `CC`. It validates `@opindex` entries, language-specific `@item -W...` annotations, and overall warning-flag documentation coverage.

## Important APIs/data structures
- Inputs: one argument `path/to/gcc/doc`, environment variable `CC` defaulting to `gcc`.
- Temporary files: `check_warning_flags_file$$.*`, `check_warning_flags_stderr$$`.
- Sed programs: `remove_problematic_flags` and `remove_problematic_help_flags`.
- Per-language loop over `c`, `c++`, `objc`, `obj-c++`.

## Control flow
The script first extracts `@opindex W...` entries from `invoke.texi`, filters problematic/generated cases, and verifies the compiler accepts them. It then iterates over four language modes, compiling an empty file of the right extension to confirm the compiler supports that front end before checking two sets of documented warnings:

- flags documented as valid for the language, which must compile cleanly
- flags documented as only valid for other languages, which must trigger the expected “valid for ... but not for” diagnostics

Finally, it tokenizes `$CC --help -v` output to find all `-W...` flags, confirms each can be passed back to the compiler, and checks that either the flag or its `-Wno-...` inverse appears somewhere in neighboring Texinfo files. Any mismatch sets a failing exit status.

## Dependencies
- POSIX shell, `sed`, `grep`, `wc`, `tr`, `sort`.
- A functioning compiler selected by `CC`.
- GCC documentation tree containing `invoke.texi` and related `.texi` files.

## Integration points
- Bridges compiler option implementation with user documentation.
- Useful after adding, removing, or re-scoping warning options across language front ends.

## Risks
- Parsing compiler stderr text is brittle across compiler versions and localization settings; the script forces `LC_ALL=C` to reduce this.
- Hard-coded allowlists for problematic flags mean some option classes are intentionally ignored.
- It scribbles temporary files in the current directory.

## Test/build signals
- Exit status `0` indicates documentation and compiler behavior are aligned for the checked warning classes.
- Separate stderr messages identify undocumented warnings, unsupported documented warnings, and incorrect language annotations.
- The language-front-end probe step explicitly reports when the compiler lacks ObjC or ObjC++ support and skips those checks.
