# Research: sources/binutils-gdb/contrib/check_GNU_style_lib.py

Source group: `group-000168-c278e6d0c953`
Grouped report: `Docs/researches/groups/group-000168-c278e6d0c953_research.md`

## `sources/binutils-gdb/contrib/check_GNU_style_lib.py`
- Purpose: patch-oriented GNU coding-style checker plus a small unit-test harness for some checks.
- Important symbols/configuration: dynamic dependency loader `import_pip3`, error container `CheckError`, check classes like `LineLengthCheck`, `TrailingWhitespaceCheck`, `FunctionParenthesisCheck`, `BracesOnSeparateLineCheck`, and main worker `check_GNU_style_file(file, format)`. Style policy is encoded as regexes and constants like `ts = 8`, `limit = 80`.
- Dependencies: third-party `termcolor` and `unidiff`; standard `re`, `sys`, `unittest`, `itertools.groupby`.
- Integration role: parses unified diffs with `PatchSet`, inspects only added lines from added/modified files, skips `testsuite` and `.py` targets, and emits either grouped console diagnostics or an `errors.err` quickfix file.
- Risks: regex heuristics can false-positive or miss constructs; the script intentionally skips Python and testsuite files; `SentenceDotEndCheck`’s regex is broad and can match many comment endings; dependency loading exits the process directly.
- Study notes: the checker is diff-based, not source-tree-based, so it enforces review-time formatting. The `if __name__ == '__main__': unittest.main()` path means direct execution without going through `check_GNU_style.py` runs unit tests rather than patch checking.
