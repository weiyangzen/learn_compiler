# Research: sources/binutils-gdb/gdb/copyright.py

Source group: `group-000292-b5bfbf687c3e`
Grouped report: `Docs/researches/groups/group-000292-b5bfbf687c3e_research.md`

## `sources/binutils-gdb/gdb/copyright.py`
- Maintenance script that updates copyright year ranges across GDB-owned trees using gnulib’s `update-copyright`, then runs `autoreconf` in affected directories.
- Important symbols/functions: `get_update_list`, `update_files`, `may_have_copyright_notice`, `run_autoreconf`; exclusion policy via `EXCLUDE_LIST`, `BY_HAND`, `MULTIPLE_COPYRIGHT_HEADERS`; environment `UPDATE_COPYRIGHT_USE_INTERVALS=2`.
- Dependencies/integration: top-level Git checkout, gnulib `import/extra/update-copyright`, `autoreconf`. Risks: relies on glob-based exclusions and a heuristic “may have copyright” scan; generated/non-FSF/multi-header files are deliberately carved out and often require manual follow-up.
