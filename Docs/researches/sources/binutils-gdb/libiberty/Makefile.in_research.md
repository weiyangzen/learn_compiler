# Research: sources/binutils-gdb/libiberty/Makefile.in

Source group: `group-000520-7473677e8820`
Grouped report: `Docs/researches/groups/group-000520-7473677e8820_research.md`

## `sources/binutils-gdb/libiberty/Makefile.in`
- Purpose: Autoconf-generated build/install recipe for `libiberty`, including multilib, PIC, and no-ASan variants.
- Important symbols/configuration: `CFILES` is the master source list; `REQUIRED_OFILES` always go into `libiberty.a`; `CONFIGURED_OFILES` are optional configure-selected additions; `PICFLAG` and `NOASANFLAG` trigger parallel archive builds in `pic/` and `noasan/`.
- Dependencies/integration: uses `config.status`, `config.h`, generated dependency rules, and recursive subdir targets for `testsuite`; installs selected headers from `../include`.
- Risks/study notes: comments explicitly require updating `CFILES`, `REQUIRED_OFILES` or configure machinery, and maintainer deps together when adding sources; archive install uses temporary `$(TARGETLIB)n` then rename to avoid partial updates; dependency tail is auto-generated and not meant for manual editing.
