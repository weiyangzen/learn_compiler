# Research: sources/binutils-gdb/gprofng/src/LoadObject.h

Source group: `group-000469-ac631ae6c795`
Grouped report: `Docs/researches/groups/group-000469-ac631ae6c795_research.md`

## `sources/binutils-gdb/gprofng/src/LoadObject.h`
- Purpose: declaration of the binary/load-object abstraction.
- Important symbols:
  - segment flags (`SEG_FLAG_DYNAMIC`, `SEG_FLAG_JVM`, etc.)
  - `seg_type` enum for text/data/bss/heap/stack/device
  - `Arch_status` enum for archive/debug-info loading outcomes
  - comparison bitmask constants (`CMP_PATH`, `CMP_RUNTIMEPATH`, `CMP_CHKSUM`)
- Key API: binary/debug access (`get_elf`, `openDebugInfo`, `read_stabs`), symbol lookup (`find_function`, `find_dbeinstr`, `find_module`), comparison helpers, and hide-function/hide-instruction creation.
- Important state: function/module vectors, module map, ELF/debug objects, runtime path, checksum, platform/word size, message queues.
- Integration role: shared object between experiments, modules, functions, and UI symbol consumers.
- Study notes: inherits both `HistableFile` and `DbeLock`, so read-stabs is intended to be thread-safe at the object level.
