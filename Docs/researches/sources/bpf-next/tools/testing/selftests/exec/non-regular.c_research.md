# Research: sources/bpf-next/tools/testing/selftests/exec/non-regular.c

Source group: `group-004615-ee7883a0c04e`
Grouped report: `Docs/researches/groups/group-004615-ee7883a0c04e_research.md`

## `sources/bpf-next/tools/testing/selftests/exec/non-regular.c`
Purpose: verifies `execv()`/`fexecve()` error codes for non-regular file types: symlink, directory, block/char device, FIFO, and socket.

Important symbols/configuration: kselftest harness fixtures `file` and `sock`; per-variant setup through `FIXTURE_VARIANT_ADD`; helpers `setup_link`, `setup_dir`, `setup_node`, `setup_fifo`; `rm()` cleanup helper. Expected errno values are variant-specific (`ELOOP` for symlink, mostly `EACCES` otherwise).

Dependencies/integration: depends on `kselftest_harness.h`, filesystem object syscalls (`symlink`, `mkdir`, `mknod`, `mkfifo`), and `fexecve()` for socket testing. It is part of exec semantics coverage rather than filesystem functionality.

Risks/study notes: `mknod()` requires privilege and uses `SKIP` on `EPERM`, so coverage varies by runner. Symlink setup searches `/bin/true` then `/usr/bin/true`; path assumptions are limited but explicit. Good example of variant-driven harness structure in selftests.
