# Research: sources/binutils-gdb/gdb/contrib/ari/update-web-ari.sh

Source group: `group-000292-b5bfbf687c3e`
Grouped report: `Docs/researches/groups/group-000292-b5bfbf687c3e_research.md`

## `sources/binutils-gdb/gdb/contrib/ari/update-web-ari.sh`
- End-to-end ARI report generator: optionally unpacks a tarball, runs ARI scans, diffs results, performs DOS filename checks, generates `ari.*` artifacts, and renders HTML index pages.
- Important symbols/functions: `ECHO`, `print_toc`, `print_table`; output files `ari.source.bug`, `ari.idx`, `ari.doc`, `index.html`; toggles like `check_source_p`, `check_doschk_p`, `update_web_p`. It computes an “ARI index” from bug counts.
- Dependencies/integration: `awk/gawk`, `sed`, `diff`, `gzip`, `doschk`, `git`-style source trees, `gdb_ari.sh`, `gdb_find.sh`, `Makefile.in`, DJGPP rename list. Risks: marked bit rot in warning/indent paths, extensive unquoted shell expansions, HTML generation via shell/awk, and many temporary-file transformations that are hard to reason about.
