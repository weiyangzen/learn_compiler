# Research: sources/bpf-next/scripts/checkkconfigsymbols.py

Source group: `group-004183-03f4807d4dcb`
Grouped report: `Docs/researches/groups/group-004183-03f4807d4dcb_research.md`

## `sources/bpf-next/scripts/checkkconfigsymbols.py`

Purpose: Python CLI that scans the git-tracked tree for Kconfig symbols referenced in source/Kconfig files but not defined in any `config`/`menuconfig` declaration. It can also diff undefined-symbol sets across commits and search for similar symbol names or candidate introducing commits.

Important symbols/configuration:
- Regex layer drives almost all parsing: `REGEX_FILE_KCONFIG`, `REGEX_SOURCE_SYMBOL`, `REGEX_KCONFIG_DEF`, `REGEX_KCONFIG_STMT`, `REGEX_NUMERIC`.
- CLI options in `parse_options()` control modes: `--commit`, `--diff`, `--find`, `--ignore`, `--sim`, `--force`, `--no-color`.
- `print_undefined_symbols()` is the main coordinator for mode selection, git resets, symbol comparison, and reporting.
- `check_symbols_helper()` builds `defined_symbols` plus inverse reference map `symbol -> files`.
- File parsers are split by domain: `parse_source_file()` finds `CONFIG_*`/`DCONFIG_*`-style references in arbitrary files; `parse_kconfig_file()` extracts definitions and referenced symbols from Kconfig statements.

Dependencies:
- Standard library only: `argparse`, `difflib`, `os`, `re`, `signal`, `subprocess`, `sys`, `multiprocessing`.
- Hard dependency on git commands via `execute()`: `git ls-files`, `git reset --hard`, `git status --porcelain`, `git rev-parse`, `git log`.

Integration role:
- Repository maintenance script for Kconfig hygiene, tied directly to git history and current checkout state.
- Uses `multiprocessing.Pool` over partitions of git-tracked files, so it is intended for whole-tree scans rather than library reuse.
- Commit/diff mode temporarily rewinds the working tree with `git reset --hard`, then restores `HEAD`.

Risks:
- Destructive behavior is explicit: commit/diff modes call `git reset --hard`; `tree_is_dirty()` is only a guard unless `--force` is used.
- Parsing is regex-based, not syntax-aware, so multiline/edge-case Kconfig constructs can be missed or misclassified.
- `find_sims(symbol, ignore, defined=[])` uses a mutable default list; repeated calls in-process can accumulate stale state.
- `partition(lst, size)` returns strided slices, which balances work but loses file locality.
- `parse_kconfig_file()` mutates loop index inside a `for i in range(...)` loop for multiline continuations; that does not skip outer-loop iterations cleanly and is easy to misread.

Study notes:
- Read the workflow in this order: `main()` -> `print_undefined_symbols()` -> `check_symbols_helper()` -> individual parsers.
- The false-positive policy is visible in `check_symbols_helper()`: hardcoded skips for `FOO/BAR/FOO_BAR/XXX` and `_MODULE` back-matching.
- Output quality depends heavily on `find_sims()` and `find_commits()`, which are auxiliary diagnosis helpers rather than core detection logic.
