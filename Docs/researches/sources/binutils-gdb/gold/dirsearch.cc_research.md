# Research: sources/binutils-gdb/gold/dirsearch.cc

Source group: `group-000431-4553018970ce`
Grouped report: `Docs/researches/groups/group-000431-4553018970ce_research.md`

## `sources/binutils-gdb/gold/dirsearch.cc`
- Purpose: implements directory-content caching and asynchronous preload for library/file search.
- Important symbols:
  - `Dir_cache`: reads one directory once and stores basenames in an `Unordered_set`.
  - `Dir_caches`: global directory-to-cache map guarded by a lock for mutation.
  - `Dir_cache_task`: `Task` subclass that preloads one directory and blocks consumers via `Task_token`.
  - `Dirsearch::initialize(...)`: creates caches, stores the directory list, and queues one preload task per directory.
  - `Dirsearch::find(...)`: searches candidate basenames across configured directories and reports sysroot status, matched directory index, and found name.
  - `find_file_in_dir_list(...)`: low-level `stat`-based search usable before options/parameters initialization.
- Dependencies: directory/stat APIs, `debug.h`, `gold-threads.h`, `options.h`, `workqueue.h`, `dirsearch.h`.
- Integration role: supports linker library/path resolution with up-front directory scans, reducing repeated filesystem probing during search.
- Risks:
  - `Dir_caches` keys are raw `const char*`; correctness depends on pointer stability and consistent string storage from option parsing.
  - Read operations are intentionally lock-free and rely on external token/blocker sequencing for safety.
  - Cache insertion has a race-avoidance check before and after directory read, but duplicate reads are still possible transiently if task scheduling changed.
- Study notes: the task-token barrier is the important design detail; consumers must wait until `token()` is unblocked before calling `find`.
