# Research: sources/bcc/libbpf-tools/path_helpers.h

Source group: `group-000067-e53338f5d387`
Grouped report: `Docs/researches/groups/group-000067-e53338f5d387_research.md`

## `sources/bcc/libbpf-tools/path_helpers.h`
- **Purpose:** Shared path serialization ABI used by BPF and userspace path helpers.
- **Important symbols/configuration:** Defines `NAME_MAX`, `MAX_PATH_DEPTH`, and `struct full_path { char pathes[NAME_MAX * MAX_PATH_DEPTH]; unsigned int depth; int failed; }`.
- **Dependencies/integration/risks:** This header fixes the memory layout for path reconstruction across kernel/user boundaries. The model is intentionally simple but space-heavy and limited to a bounded number of path components.
