# Research: sources/bpf-next/kernel/audit_fsnotify.c

Source group: `group-003897-e4dd596e4a79`
Grouped report: `Docs/researches/groups/group-003897-e4dd596e4a79_research.md`

## `sources/bpf-next/kernel/audit_fsnotify.c`
- Purpose: fsnotify-backed tracking for `AUDIT_EXE` path rules, keeping stored executable path metadata aligned with inode changes and auto-removing invalidated rules.
- Important symbols/config: `struct audit_fsnotify_mark` stores child path, `(dev, ino)`, attached fsnotify mark on the parent directory, and owning `audit_krule`. `audit_alloc_mark()` builds a mark for a path; `audit_mark_handle_event()` updates `(dev, ino)` on create/move/delete events or auto-removes rules on self-delete/unmount/move-self. `audit_fsnotify_init()` is a `device_initcall`.
- Dependencies: fsnotify backend, path lookup via `kern_path_parent()`, audit rule deletion/logging, and audit config-change record helpers.
- Integration role: `auditfilter.c` uses `audit_alloc_mark()` for `AUDIT_EXE` fields, and `audit_watch.c` uses `audit_mark_compare()` / `audit_mark_path()` / `audit_remove_mark()`.
- Risks: marks are attached to parent directories while storing child metadata, so correctness depends on `audit_compare_dname_path()` matching the last path component. Auto-removal is destructive and triggered by fs events; transient rename/delete scenarios need careful reasoning.
- Study notes: separate this from `audit_watch.c`: both use fsnotify, but this file is specifically for executable-path matching, not general watched-rule parents.
