# Research: sources/binutils-gdb/gprofng/src/gp-print.h

Source group: `group-000474-394e88fc69f8`
Grouped report: `Docs/researches/groups/group-000474-394e88fc69f8_research.md`

## `sources/binutils-gdb/gprofng/src/gp-print.h`
Declares the `er_print` class used by `gp-display-text.cc` plus the IPC entry point. The interface shows the text-display engine’s breadth: command parsing, interactive/script execution, many reporting helpers, object/filter management, memory/index object support, dump/debug commands, and output-file control. This header is useful as a map of command coverage and dependencies (`DbeView`, `Histable`, `Print`); the sheer surface area suggests the implementation is a monolith rather than a narrowly factored command registry.
