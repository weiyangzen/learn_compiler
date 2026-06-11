# Research: sources/bpf-next/kernel/audit_watch.c

Source group: `group-003897-e4dd596e4a79`
Grouped report: `Docs/researches/groups/group-003897-e4dd596e4a79_research.md`

## `sources/bpf-next/kernel/audit_watch.c`
- Purpose: inode watch implementation for non-recursive audit path rules, maintaining per-parent fsnotify marks and per-child watch objects that map paths to `(dev, ino)` for inode-hash filtering.
- Important symbols/config: `struct audit_watch` holds path, device/inode identity, parent link, and attached rules; `struct audit_parent` owns a parent-directory fsnotify mark plus child watch list. Key flows: `audit_to_watch()`, `audit_add_watch()`, `audit_remove_watch_rule()`, `audit_watch_handle_event()`, `audit_update_watch()`, `audit_remove_parent_watches()`, plus executable helpers `audit_dupe_exe()` and `audit_exe_compare()`.
- Dependencies: fsnotify backend, path lookup, audit inode hash lists from `audit.c`, rule duplication/free helpers from `auditfilter.c`, and executable-path marks from `audit_fsnotify.c`.
- Integration role: `auditfilter.c` uses it when parsing `AUDIT_WATCH` fields and when inserting/removing rules. Runtime matching later uses updated inode numbers instead of repeated path walks.
- Risks: updates replace rules rather than mutating them in place, to preserve RCU readers; partial failure in duplication causes rule removal. Parent/watch refcounting is manual and easy to break. Event-driven invalidation can race current auditing, hence the explicit `audit_filter_inodes()` call before destructive updates.
- Study notes: distinguish “parent” from “watch”: the parent is the fsnotify anchor on a directory, while each watch corresponds to one configured child path under that parent.
