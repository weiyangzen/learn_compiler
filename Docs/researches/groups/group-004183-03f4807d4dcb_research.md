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

## `sources/bpf-next/scripts/checkpatch.pl`

Purpose: large Perl-based patch/style checker for kernel-oriented workflows. It validates commit messages, patch structure, file permissions, SPDX usage, Kconfig help text, C/C/DT coding style, API preferences, and many semantic heuristics; it can also emit experimental auto-fixes.

Important symbols/configuration:
- Global option/config state is established at startup with `Getopt::Long`, optional `.checkpatch.conf`, and defaults such as `max_line_length=100`, `min_conf_desc_length=4`, `tabsize=8`, `color=auto`, `allow_c99_comments=1`.
- Reporting core: `show_type()`, `report()`, and wrappers `ERROR`, `WARN`, `CHK`; message-type filtering is driven by `--types` / `--ignore`.
- Type parsing is regex-driven and dynamically rebuilt by `build_types()`, using globals like `$Type`, `$Declare`, `$Modifier`, `$Ident`, `$balanced_parens`.
- Context extraction helpers (`ctx_statement_block`, `ctx_statement_full`, `ctx_block_get`, `ctx_has_comment`) support multi-line structural checks without a full parser.
- `process()` is the central engine: prescans/sanitizes input, tracks patch state (`$is_patch`, `$in_commit_log`, `$realfile`, `$realline`), runs hundreds of checks, accumulates fixes, and prints summaries.
- Auto-fix plumbing is handled with `@fixed`, `@fixed_inserted`, `@fixed_deleted`, plus `fix_inserted_deleted_lines()`.

Dependencies:
- Perl core/common modules: `strict`, `warnings`, `POSIX`, `File::Basename`, `Cwd`, `Term::ANSIColor`, `Encode`, `Getopt::Long`.
- External tool usage is extensive: `git`, `diff`, `find`, `grep`, `python3`, `scripts/get_maintainer.pl`, `scripts/spdxcheck.py`.
- Data files loaded from nearby tree paths: `spelling.txt`, `const_structs.checkpatch`, documentation `../Documentation/dev-tools/checkpatch.rst`, optional codespell dictionary, optional typedef file.

Integration role:
- Sits in `scripts/` as a repo-native lint gate for patches, single files, or git revisions (`--git`).
- Strongly coupled to kernel tree layout via `top_of_kernel_tree()`, path-specific rules, MAINTAINERS/devicetree checks, SPDX validation, and BPF/DT/userspace exceptions.
- Acts as both policy engine and fixer; output is intended for contributor review rather than strict machine consumption.

Risks:
- Heavy use of global mutable state makes behavior hard to localize; many helpers depend on ambient globals like `@lines`, `@rawlines`, `$realfile`, `$check`, `$prefix`.
- The checker is heuristic and regex-based, not AST-based; complex declarations/macros can trigger false positives/negatives.
- `--fix` / `--fix-inplace` is clearly experimental and may rewrite patches incorrectly.
- Shell-outs are numerous and sometimes embedded in backticks; behavior depends on environment, installed tools, repo state, and English git output.
- Performance and maintainability risk are high: one very large `process()` routine mixes patch parsing, semantic state tracking, and rule execution.
- There is a likely visible bug in `read_words()`: it opens `$words` but closes `$file`, suggesting a wrong filehandle close.

Study notes:
- Best reading order is startup/config path, then helper families, then `process()`.
- The file is effectively a rule database plus a lightweight parser. Group rules mentally by layer: patch metadata, formatting/spacing, declarations/types, APIs, kernel-specific semantics, and fix generation.
- Dynamic type discovery via `possible()` and `build_types()` is important: the checker learns candidate local typedef-like tokens from code it scans.
- Many checks are path-sensitive (`exclude_global_initialisers`, `is_userspace`, DT binding paths, `include/uapi`, `drivers/staging`, BPF exceptions), so file location is part of rule semantics.
