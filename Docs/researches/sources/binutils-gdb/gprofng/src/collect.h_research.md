# Research: sources/binutils-gdb/gprofng/src/collect.h

Source group: `group-000473-dd5cb609e14a`
Grouped report: `Docs/researches/groups/group-000473-dd5cb609e14a_research.md`

## `sources/binutils-gdb/gprofng/src/collect.h`
This declares the `collect` application class, which wraps argument parsing, target validation, environment setup, MPI handling, warning logging, and final target launch. Important symbols are `Exec_status` for executable classification, `DtraceTool`, the `Coll_Ctrl *cc` composition point, and helpers around `LD_PRELOAD`/audit/library-path mutation (`putenv_libcollector_*`, `add_ld_preload`, `env_strip`). Dependencies include BeOS-style `Application`, `Coll_Ctrl`, and `Elf`, making this a thin orchestrator over configuration, ELF inspection, and process launch. Risks are concentrated in large private mutable state (`origargv`, `targ_index`, preload arrays, Java fields), many side-effecting environment helpers, and the fact that launch correctness depends on coordinated behavior spread across multiple translation units like `count.cc` and `envsets.cc`.
