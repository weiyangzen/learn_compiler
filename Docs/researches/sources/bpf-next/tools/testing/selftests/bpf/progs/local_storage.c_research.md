# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/local_storage.c

Source group: `group-004593-6b059b8cebd6`
Grouped report: `Docs/researches/groups/group-004593-6b059b8cebd6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/local_storage.c`
Purpose: positive local-storage coverage for inode, socket, and task storage maps in LSM hooks. `exec` seeds task/inode storage with the current executable inode and dummy value; `unlink_hook`, `inode_rename`, `socket_bind`, and `socket_post_create` verify get/create/delete flows, multi-map associations, and use task storage to block self-unlink. Integration role: this is the main reference for local storage helpers in real hooks.
