# Research: sources/bpf-next/include/linux/fs_pin.h

Source group: `group-003758-9554b61eab0a`
Grouped report: `Docs/researches/groups/group-003758-9554b61eab0a_research.md`

## `sources/bpf-next/include/linux/fs_pin.h`
Purpose: small API for mount/superblock “pins” that block teardown until released.
Key symbols/config: `struct fs_pin` with waitqueue, list hooks, completion flag, and `kill` callback; `init_fs_pin()`, `pin_remove()`, `pin_insert()`, `pin_kill()`.
Dependencies/integration: integrates with `vfsmount` and superblock pin lists via `s_list`/`m_list`.
Risks/study notes: `init_fs_pin()` does not initialize `done`; callers must understand lifetime rules around asynchronous `kill()` and wakeups.
