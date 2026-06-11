# Research: sources/binutils-gdb/gnulib/import/extra/gendocs.sh

Source group: `group-000419-f80d3b759cd8`
Grouped report: `Docs/researches/groups/group-000419-f80d3b759cd8_research.md`

## `sources/binutils-gdb/gnulib/import/extra/gendocs.sh`
Purpose: shell script to generate Texinfo manuals in multiple formats (info, dvi, pdf, text, html, optional docbook), package source tarballs, and build an index page from a template. Important configuration comes from command-line options and environment variables like `MAKEINFO`, `TEXI2DVI`, `TEXI2HTML`, `DOCBOOK2*`, `SETLANG`, and `GENDOCS_TEMPLATE_DIR`; key helpers are `calcsize`, `copy_images`, and `html_split`. Integration role is tooling rather than runtime code, automating GNU documentation publishing workflows around Texinfo. Risks: heavy use of `eval`, broad shell quoting surface, toolchain/version assumptions, and a likely bug where `--no-html` sets `generate_ascii=false` instead of `generate_html=false`.
