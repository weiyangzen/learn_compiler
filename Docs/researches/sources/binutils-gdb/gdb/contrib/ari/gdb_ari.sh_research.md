# Research: sources/binutils-gdb/gdb/contrib/ari/gdb_ari.sh

Source group: `group-000292-b5bfbf687c3e`
Grouped report: `Docs/researches/groups/group-000292-b5bfbf687c3e_research.md`

## `sources/binutils-gdb/gdb/contrib/ari/gdb_ari.sh`
- Main ARI static-analysis driver: parses `-W...` options, then runs a large GNU awk program that scans source text for policy/style/API violations and emits categorized findings.
- Important symbols: warning categories (`regression`, `code`, `comment`, `deprecated`, `legacy`, `obsolete`, `gettext`, `deprecate`, `internal`, `gdbarch`, `macro`), helper awk functions `print_bug`, `fix`, `fail`, and many regex-based rules for forbidden headers, deprecated APIs, naming/style issues, and first-column/function formatting.
- Dependencies/integration: requires GNU awk semantics (`gensub`, arrays, regex-heavy processing); consumes file lists from `gdb_find.sh`; feeds `update-web-ari.sh`. Risk is parser brittleness: it strips comments/strings heuristically, so false positives/negatives are possible, especially for multiline constructs and nontrivial macro code.
