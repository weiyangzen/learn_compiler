# Research: sources/bcc/libbpf-tools/path_helpers.bpf.h

Source group: `group-000067-e53338f5d387`
Grouped report: `Docs/researches/groups/group-000067-e53338f5d387_research.md`

## `sources/bcc/libbpf-tools/path_helpers.bpf.h`
- **Purpose:** eBPF-side helpers for serializing a dentry/mount path chain into the project’s `full_path` buffer format.
- **Important symbols/configuration:** `bpf_dentry_full_path()` walks upward through dentries and across mount parents, writing one path component per `NAME_MAX` slot and incrementing `path_depth`; `bpf_getcwd()` seeds that walk from `current->fs->pwd`.
- **Dependencies/integration/risks:** Depends on CO-RE access to `task_struct`, `dentry`, and mount internals plus the shared format in `path_helpers.h`. It integrates with `opensnoop.bpf.c` when `full_path` is requested. Risks are bounded depth (`MAX_PATH_DEPTH`), silent truncation when components exceed `name_len`, and dependence on mount internals (`struct mount`) that are more brittle than higher-level helpers.
