# Research: sources/binutils-gdb/config/multi.m4

Source group: `group-000166-f214822fe980`
Grouped report: `Docs/researches/groups/group-000166-f214822fe980_research.md`

## `sources/binutils-gdb/config/multi.m4`
Purpose: add multilib configure support and inject `config-ml.in` processing into generated Makefiles.

Important symbols/configuration: `AM_ENABLE_MULTILIB`; handles `--enable-multilib`, computes `multi_basedir`, may set `cross_compiling=maybe`, installs `AC_OUTPUT_COMMANDS` hook sourcing `config-ml.in`. Dependencies: multilib helper variables like `with_multisubdir`, `with_multisrctop`, `with_target_subdir`. Integration role: bridge between configure and recursive multilib makefile generation. Risks/study notes: relies on output-time shell hooks and multiple hidden `--with-*` knobs; cross-compiling state is deliberately loosened to `maybe`.
