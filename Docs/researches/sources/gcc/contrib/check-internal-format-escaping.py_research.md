# Research: sources/gcc/contrib/check-internal-format-escaping.py

## Purpose
Lints GCC translation template or translation files for diagnostics-style issues, especially messages marked `gcc-internal-format`. It enforces quoting conventions, placeholder consistency, wording guidance, and duplicate message-pattern detection.

## Important APIs/data structures
- Global `seen_warnings` counter keyed by diagnostic text.
- Helpers `location(msg)` and `warn(...)`.
- `lint_gcc_internal_format(msg)`: main rule suite for one PO entry.
- `lint_diagnostics_differing_only_in_placeholders(po)`: cross-entry duplicate-pattern detector.
- `lint_file(po)` and `main()`.
- Uses `polib.POEntry` and `polib.POFile` as the core data model.

## Control flow
`main()` parses a PO/POT file with `polib` and calls `lint_file`. For each non-obsolete, non-fuzzy entry flagged `gcc-internal-format`, `lint_gcc_internal_format` runs several nested checks: command-line options outside `%<...%>`, builtins outside quotes, plain apostrophes, missing space before `%<`, underscores outside quotes, ambiguous “may not”, unbalanced quotes, mismatched literal placeholders between `msgid` and `msgstr`, single spacing after sentences, and non-canonical quoting around `%s`.

After per-entry linting, the script normalizes `%<literal%>` placeholders to `%qs` to find structurally duplicate diagnostics that differ only in quoted literals. Warnings are printed as they are found, and a summary groups repeated warning texts by frequency.

## Dependencies
- Standard library: `argparse`, `re`, `collections.Counter`, `typing`.
- Third-party: `polib`.
- Semantic dependency on GCC diagnostic style conventions documented in the file header.

## Integration points
- Targets `gcc.pot` and translation catalogs such as `de.po`.
- Supports suppression through PO flags of the form `gcclint:ignore:<diagnostic_id>`.
- Useful in localization or diagnostics-maintenance workflows.

## Risks
- Heuristic regex checks can generate false positives or miss context-sensitive cases.
- Duplicate-pattern detection assumes `%<...%>` content is the only meaningful structural difference.
- The script reports warnings but does not currently convert them into nonzero exit status itself.

## Test/build signals
- A successful lint run prints either only a blank-line summary or a list of warnings followed by grouped counts.
- Presence of `gcc-internal-format` flags in the input file determines how much of the rule set is exercised.
- Suppression flags in PO entries are an explicit operational signal that some known exceptions are tolerated.
