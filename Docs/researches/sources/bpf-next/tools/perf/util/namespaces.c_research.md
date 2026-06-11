# Research: sources/bpf-next/tools/perf/util/namespaces.c

Source group: `group-004557-7cae74de6851`
Grouped report: `Docs/researches/groups/group-004557-7cae74de6851_research.md`

## `sources/bpf-next/tools/perf/util/namespaces.c`
- Purpose: tracks namespace metadata from perf namespace records and provides `nsinfo` helpers for mount-namespace switching and PID-namespace awareness.
- Important symbols: `perf_ns__name`, `namespaces__new/free`, `nsinfo__new/copy/get/put`, `nsinfo__init`, `nsinfo__mountns_enter/exit`, `nsinfo__realpath`, `nsinfo__stat`, `nsinfo__is_in_root_namespace`.
- Dependencies/integration: uses `/proc/*/ns/mnt` and `/proc/*/status`, `setns`, RC-check/refcount helpers, and is designed to let symbol/DSO/path resolution happen inside a target process’s mount namespace.
- Risks/study notes: procfs races are expected if target processes exit mid-init; mountns enter/exit must preserve cwd and fd state correctly; PID namespace parsing relies on `Tgid:`/`NStgid:` textual status layout.
