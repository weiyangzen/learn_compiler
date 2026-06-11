# Research: sources/bcc/src/cc/frontends/clang/kbuild_helper.h

Source group: `group-000073-8fa11a25c3da`
Grouped report: `Docs/researches/groups/group-000073-8fa11a25c3da_research.md`

## `sources/bcc/src/cc/frontends/clang/kbuild_helper.h`
Purpose: declares helpers for temporary directories, directory push/pop, kernel-header extraction, and kbuild flag generation. Important symbols are RAII helpers `DirStack` and `TmpDir`, `KBuildHelper`, `FILEPtr`, and `get_proc_kheaders()`. Dependencies are POSIX filesystem/process APIs and `PROC_KHEADERS_PATH`. Integration role: supports `loader.cc` compilation setup and kernel-header fallback behavior. Risk: `TmpDir` and `DirStack` encode cleanup policy in destructors, so misuse across long-lived scopes can have surprising side effects.
