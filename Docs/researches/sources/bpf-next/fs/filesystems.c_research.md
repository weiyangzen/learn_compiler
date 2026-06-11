# Research: sources/bpf-next/fs/filesystems.c

Source group: `group-003584-7ac698091ee9`
Grouped report: `Docs/researches/groups/group-003584-7ac698091ee9_research.md`

## `sources/bpf-next/fs/filesystems.c`
- Purpose: maintains the global linked list of registered filesystem types, lookup/autoload helpers, proc/sysfs exposure, and registration/unregistration APIs.
- Important symbols: `register_filesystem()`, `unregister_filesystem()`, `get_fs_type()`, `__get_fs_type()`, `find_filesystem()`, optional `sysfs` syscall handlers, and `/proc/filesystems` show logic.
- Dependencies/integration: uses module refcounting (`try_module_get`, `module_put`), `request_module("fs-%s")`, fs parameter description validation, procfs/sysctl/sysfs conditionals, and RCU grace period after unregister.
- Risks: callers must respect module lifetime rules; names with subtype suffixes require `FS_HAS_SUBTYPE`; unregister waits for RCU readers after unlinking from the global list.
- Study notes: locking is classic rwlock over a simple list, with the design relying on either holding the list lock or holding a module reference before dereferencing a filesystem type.
