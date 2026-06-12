# Research: sources/gcc/contrib/check_GNU_style_lib.py

## Purpose
Shared Python implementation of GNU coding-style patch checks, replacing the older shell script with a structured parser over unified diffs. It defines reusable check classes, quickfix/stdout reporting modes, and a small unit-test block for selected checks.

## Important APIs/data structures
- Dynamic dependency loader `import_pip3` for `termcolor.colored` and `unidiff.PatchSet`.
- `CheckError`: structured representation of one violation.
- Check classes: `LineLengthCheck`, `SpacesCheck`, `SpacesAndTabsMixedCheck`, `TrailingWhitespaceCheck`, `SentenceSeparatorCheck`, `SentenceEndOfCommentCheck`, `SentenceDotEndCheck`, `FunctionParenthesisCheck`, `SquareBracketCheck`, `ClosingParenthesisCheck`, `BracesOnSeparateLineCheck`, `TrailingOperatorCheck`.
- Test cases: `LineLengthTest`, `TrailingWhitespaceTest`, `SpacesAndTabsMixedTest`.
- Main API: `check_GNU_style_file(file, format)`.

## Control flow
The module imports required third-party packages on demand and exits with a pip-install hint if missing. `check_GNU_style_file` instantiates all rule objects, parses the diff with `PatchSet`, skips testsuite files, Python files, and `libstdc++-v3`, and visits only added lines in added or modified files. Each added line is checked by every rule, accumulating `CheckError` objects.

Reporting then branches by format. `stdio` groups errors by message and prints colored/annotated source excerpts plus an exit code of `1` on any error. `quickfix` writes `errors.err` entries of the form `file:line:col:message` for editor integration. If the file is run as a script, `unittest.main()` executes the embedded tests instead of the patch checker.

## Dependencies
- Standard library: `sys`, `re`, `unittest`, `itertools`.
- Third-party: `termcolor`, `unidiff`.

## Integration points
- Called by `check_GNU_style.py`.
- Reimplements most of the rule surface from `check_GNU_style.sh` with better structure and machine-readable quickfix output.
- Embedded unit tests provide direct regression coverage for selected rule classes.

## Risks
- Some rules are deliberately approximate and note known false positives, for example brace checks on C99 compound literals.
- The module exits directly when dependencies are missing, which is convenient for CLI use but less friendly for embedding.
- Skipping `.py` files and testsuite files is policy encoded here, so expanding scope requires code changes rather than configuration.

## Test/build signals
- `unittest.main()` gives a lightweight self-test mode when the file is executed directly.
- `stdio` grouped output and `quickfix` `errors.err` emission are the two supported consumer interfaces.
- Nonzero exit status from `check_GNU_style_file` is the primary automation signal for patch rejection.
