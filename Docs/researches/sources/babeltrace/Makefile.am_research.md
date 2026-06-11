# Research: sources/babeltrace/Makefile.am

Source group: `group-000001-6cdc80a75dca`
Grouped report: `Docs/researches/groups/group-000001-6cdc80a75dca_research.md`

## `sources/babeltrace/Makefile.am`
Purpose: top-level Automake orchestration for the Babeltrace subtree. Important symbols: `ACLOCAL_AMFLAGS = -I m4`, `SUBDIRS` includes `include`, `src`, `doc`, and conditionally `tests`; `dist_doc_DATA`, `dist_noinst_DATA`, and `EXTRA_DIST` enumerate shipped docs, license texts, `pyproject.toml`, `version`, and shell completion assets. Dependencies: Automake conditionals from `configure.ac`, especially `ENABLE_TESTS`. Integration role: controls distribution contents and the recursive build graph. Risks/study notes: when tests are disabled it installs a custom `check-local` warning instead of silently skipping, which matters for CI expectations.
