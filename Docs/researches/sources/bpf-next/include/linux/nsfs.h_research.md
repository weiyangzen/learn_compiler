# Research: sources/bpf-next/include/linux/nsfs.h

Source group: `group-003793-afbbbfa5b306`
Grouped report: `Docs/researches/groups/group-003793-afbbbfa5b306_research.md`

## `sources/bpf-next/include/linux/nsfs.h`
- Purpose: declares namespace-fs helpers for turning namespace objects into paths/names and for working with current task namespaces.
- Important symbols/config: `ns_get_path()`, `ns_get_path_cb()`, `ns_match()`, `ns_get_name()`, `nsfs_init()`, `_Generic` macro `__current_namespace_from_type()`, `current_in_namespace()`, and `nsproxy_ns_active_get/put()`.
- Dependencies/integration: depends on `ns_common.h`, creds, pid namespaces, `task_struct`, and `nsproxy`; bridges namespace lifetime management with proc/nsfs exposure.
- Risks/study notes: `_Generic` current-namespace mapping makes “current namespace equality” type-safe but only for listed namespace types; `nsproxy_ns_active_get/put()` implies nsproxy carries active refs distinct from plain object refs.
