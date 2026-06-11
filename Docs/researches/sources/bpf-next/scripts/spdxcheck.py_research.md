# Research: sources/bpf-next/scripts/spdxcheck.py

Source group: `group-004191-6596a60a354d`
Grouped report: `Docs/researches/groups/group-004191-6596a60a354d_research.md`

## `sources/bpf-next/scripts/spdxcheck.py`
- Purpose: validates SPDX identifiers/expressions in repository files and reports missing/invalid headers plus optional directory/file statistics.
- Important symbols: `read_spdxdata()` builds allowed license/exception sets from `LICENSES`; `id_parser` uses PLY lexer/parser to validate expressions including `AND/OR/WITH`; `parse_lines()` scans first `maxlines` lines for `SPDX-License-Identifier:`; exclusion handled by `pattern` and `read_exclude_file()`.
- Dependencies/integration: depends on `ply`, `gitpython` (`git.Repo`), repository `LICENSES/` contents, and optional `scripts/spdxexclude`. It traverses git trees rather than raw filesystem recursion for repo-wide checks.
- Risks/study notes: expression extraction is heuristic and line-oriented; malformed/multi-line comments or odd encodings may bypass or misparse. `t_ID()` contains a debug `print(tok)` on missing-parentheses path, suggesting leftover noisy behavior in an error case.
