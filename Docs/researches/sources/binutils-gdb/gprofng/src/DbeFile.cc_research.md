# Research: sources/binutils-gdb/gprofng/src/DbeFile.cc

Source group: `group-000465-6a3aeb6ff32d`
Grouped report: `Docs/researches/groups/group-000465-6a3aeb6ff32d_research.md`

## `sources/binutils-gdb/gprofng/src/DbeFile.cc`
Purpose: resolves experiment-related file references to real files, archive entries, classpath entries, or pathmapped replacements.

Important symbols/configuration: constructor canonicalizes `name`; state includes `filetype` flags, `location`, `orig_location`, `container`, `jarFile`, `experiment`, `need_refind`, `inArchive`, and cached `stat` data. `get_location()` is the core resolution pipeline. Java handling recognizes `zip:`, `jar:file:`, and `file:` origin syntaxes.

Dependencies: `DbeSession`, `Experiment`, `ExpGroup`, `DbeJarFile`, filesystem helpers (`dbe_stat`, `canonical_path`, `check_access`), path utilities, session search path/pathmap/classpath state.

Integration role: central path resolver shared by load objects, source files, Java classes, archive contents, and remapped binaries/sources.

Risks: extensive raw-string ownership and mutation; `get_location()` mutates internal flags and may extract temporary files. Search order is subtle and behavior changes with `archive_mode`, `filetype`, `orig_location`, and session pathmaps. Temporary extracted jar members are tracked indirectly through `dbeSession->tmp_files`.

Study notes: read `get_location()` in phases: archives/pathmaps, experiment archive lookup, Java-specific lookup, global archive mode, setpath/classpath fallback, then direct filesystem probe.
