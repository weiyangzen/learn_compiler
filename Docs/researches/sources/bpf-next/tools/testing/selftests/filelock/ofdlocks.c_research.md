# Research: sources/bpf-next/tools/testing/selftests/filelock/ofdlocks.c

Source group: `group-004615-ee7883a0c04e`
Grouped report: `Docs/researches/groups/group-004615-ee7883a0c04e_research.md`

## `sources/bpf-next/tools/testing/selftests/filelock/ofdlocks.c`
Purpose: validates open-file-description lock behavior (`F_OFD_SETLK`/`F_OFD_GETLK`) for conflict detection and lock info reporting.

Important symbols/configuration: helpers `lock_set()` and `lock_get()` force `l_pid = 0` and `l_whence = SEEK_SET`, as required for OFD locks. The test uses two opens of the same file to compare cross-fd behavior and checks special `F_UNLCK` query semantics including `l_len == 0`.

Dependencies/integration: `fcntl` OFD lock commands and `kselftest.h`. It is a standalone userspace regression probe for kernel file locking semantics.

Risks/study notes: uses `assert()` and returns `-1` directly instead of full kselftest pass/fail accounting, so reporting style is older/inconsistent. It leaves more semantic intent in messages than in structured assertions. Good for understanding OFD vs classic POSIX lock query behavior.
