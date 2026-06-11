# Research: sources/binutils-gdb/gprofng/src/gp-archive.cc

Source group: `group-000474-394e88fc69f8`
Grouped report: `Docs/researches/groups/group-000474-394e88fc69f8_research.md`

## `sources/binutils-gdb/gprofng/src/gp-archive.cc`
Implements the `gprofng archive` CLI that copies binaries, debug files, objects, and sources into an experiment archive. `er_archive` tracks option state (`force`, `quiet`, `descendant`, `use_relative_path`, `s_option`, regex `mask`), `check_args` parses archiving modes and output redirection, `start` opens the founder experiment plus descendants, gathers `LoadObject`/`DbeFile` candidates, and archives primary, debug, alternate-debug, ancillary, module, and source files. Integration is with `DbeSession`, `ArchiveExp`, `LoadObject`, `Elf`, and `DbeFile`; the main risk is `clean_old_archive` using `system("/bin/rm -rf ...")` on a formatted path, which is shell-sensitive and destructive.
