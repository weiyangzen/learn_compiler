# Research: sources/bpf-next/include/linux/cpuhplock.h

Source group: `group-003751-f1979879b43a`
Grouped report: `Docs/researches/groups/group-003751-f1979879b43a_research.md`

## `sources/bpf-next/include/linux/cpuhplock.h`
Defines CPU hotplug locking and offlining control: read/write lock APIs, disable/enable helpers, removal entry points, and a scope guard for `cpus_read_lock`. It bridges callers to the global hotplug exclusion model; the key study note is that with `CONFIG_HOTPLUG_CPU=n` most operations become no-ops or permission failures, so lock semantics and hotplug safety guarantees disappear.
