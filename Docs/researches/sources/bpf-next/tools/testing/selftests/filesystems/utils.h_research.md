# Research: sources/bpf-next/tools/testing/selftests/filesystems/utils.h

Source group: `group-004616-2603ebd6e391`
Grouped report: `Docs/researches/groups/group-004616-2603ebd6e391_research.md`

## `sources/bpf-next/tools/testing/selftests/filesystems/utils.h`
Purpose: public declarations and a small inline `switch_userns()` helper for `utils.c`.

Important symbols/configuration: exports namespace FD creation, cap manipulation, ID switching, namespace setup, pid waiting, file writing, and mount ID lookup. `switch_userns()` composes `setns(CLONE_NEWUSER)`, `switch_ids()`, and optional `caps_down()`.

Dependencies: libcap types, namespace syscalls, `utils.c`.

Integration role: shared contract for filesystem selftests.

Risks: `switch_userns()` only enters a user namespace, not a mount namespace, and callers must understand that distinction.

Study notes: this header is the quickest summary of the helper API surface used across overlayfs/statmount/open_tree tests.
