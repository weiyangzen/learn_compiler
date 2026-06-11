# Research: sources/bpf-next/fs/ocfs2/cluster/sys.c

Source group: `group-003639-fbb249368102`
Grouped report: `Docs/researches/groups/group-003639-fbb249368102_research.md`

## `sources/bpf-next/fs/ocfs2/cluster/sys.c`
Creates `/sys/fs/o2cb`, exposes the nodemanager interface revision, and installs/removes the logmask sysfs subtree. Important symbols are `o2cb_sys_init()`, `o2cb_sys_shutdown()`, the `interface_revision` attribute, and the private `o2cb_kset`. It integrates the cluster stack with generic sysfs and bootstraps `masklog`’s control surface; risk is low, mainly initialization/teardown ordering with the nodemanager module lifecycle. Study notes: this is the root of the user-visible sysfs control plane.
