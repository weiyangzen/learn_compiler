# Research: sources/elfutils/config/Makefile.am

Source group: `group-004705-8274f628001c`
Grouped report: `Docs/researches/groups/group-004705-8274f628001c_research.md`

## `sources/elfutils/config/Makefile.am`
- Purpose: Automake file for generating/installing config artifacts and pkg-config files.
- Key symbols/configuration: `EXTRA_DIST` lists templates and helper files; installs `libelf.pc`, `libdw.pc`, optionally `libdebuginfod.pc`; `all-local` rewrites `profile.fish`; `install-data-local` drops profile scripts and default debuginfod URL/certpath files; maintainer mode regenerates `elfutils.spec.in` changelog entries from `NEWS`.
- Dependencies/integration/risks: Depends on automake conditionals like `LIBDEBUGINFOD` and `MAINTAINER_MODE`. Integration role is packaging/install glue. Risk is in-place `sed -i` mutation of `profile.fish` during build and changelog generation’s dependence on git user config and `NEWS` formatting.
