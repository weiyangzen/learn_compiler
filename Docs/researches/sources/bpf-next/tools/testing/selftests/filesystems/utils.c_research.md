# Research: sources/bpf-next/tools/testing/selftests/filesystems/utils.c

Source group: `group-004616-2603ebd6e391`
Grouped report: `Docs/researches/groups/group-004616-2603ebd6e391_research.md`

## `sources/bpf-next/tools/testing/selftests/filesystems/utils.c`
Purpose: shared filesystem selftest support for user namespace creation, uid/gid mapping, capability dropping, process synchronization, and mount-id lookup.

Important symbols/configuration: internal linked-list model for id mappings; `do_clone()` uses an 8 MiB stack; `get_userns_fd*()` synthesizes user namespaces and returns namespace fds; `switch_ids()`, `setup_userns()`, `enter_userns()`, `caps_down()`, `cap_down()`, `wait_for_pid()`, `get_unique_mnt_id()` are the exported workhorses.

Dependencies: libcap, raw namespace syscalls, `/proc/<pid>/{uid,gid}_map`, `/proc/<pid>/setgroups`, `statx`, `wrappers.h`, `kselftest.h`.

Integration role: central helper layer for filesystem tests that need realistic namespace/capability setup without duplicating low-level procfs mapping logic.

Risks: some return conventions are inconsistent (`bool`-typed helpers returning negative errno via `syserror`); `create_userns_hierarchy()` uses `CLONE_FILES|CLONE_VM`, which makes fd/memory interactions subtle. Several helpers assume procfs mapping writes are permitted in the runtime environment.

Study notes: `setup_userns()` creates both mount and user namespaces and privatizes `/`; `enter_userns()` only creates a user namespace. That difference matters in tests relying on mount isolation.
