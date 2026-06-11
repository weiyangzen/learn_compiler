# Research: sources/bpf-next/tools/testing/selftests/filesystems/fclog.c

Source group: `group-004615-ee7883a0c04e`
Grouped report: `Docs/researches/groups/group-004615-ee7883a0c04e_research.md`

## `sources/bpf-next/tools/testing/selftests/filesystems/fclog.c`
Purpose: validates fscontext log behavior exposed through `read()` on `fsopen()` file descriptors: empty log, error message emission, persistence across `fsmount`, and `EMSGSIZE` semantics.

Important symbols/configuration: custom errno-aware assertion macros `ASSERT_ERRNO*`, fixture `ns` that isolates a mount namespace, and tests `fscontext_log_enodata`, `fscontext_log_errorfc`, `fscontext_log_errorfc_after_fsmount`, `fscontext_log_emsgsize`.

Dependencies/integration: fsopen/fsconfig/fsmount/move_mount libc wrappers, mount namespace setup, and kselftest harness. It focuses on the new mount API’s diagnostic channel rather than mount success itself.

Risks/study notes: the expected message string is exact (`"e tmpfs: Unknown parameter 'invalid-arg'\n"`), so kernel message wording changes would break the test. Useful for understanding how fscontext errors are buffered and consumed.
