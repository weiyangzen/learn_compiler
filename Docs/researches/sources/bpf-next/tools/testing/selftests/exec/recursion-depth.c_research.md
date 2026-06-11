# Research: sources/bpf-next/tools/testing/selftests/exec/recursion-depth.c

Source group: `group-004615-ee7883a0c04e`
Grouped report: `Docs/researches/groups/group-004615-ee7883a0c04e_research.md`

## `sources/bpf-next/tools/testing/selftests/exec/recursion-depth.c`
Purpose: validates that a `#!` script whose interpreter points to itself fails with `ELOOP` rather than recursing indefinitely.

Important symbols/configuration: creates a private mount namespace, mounts `ramfs` on `/tmp`, writes `#! /tmp/1` into `/tmp/1`, then `execve()`s it and checks for `rv == -1 && errno == ELOOP`. `ksft_set_plan(1)` marks it as a single assertion test.

Dependencies/integration: namespace and mount syscalls (`unshare`, `mount`), standard file creation/write, and `kselftest.h`. It isolates side effects by remounting `/tmp` privately.

Risks/study notes: requires working mount namespace support and permission to `unshare(CLONE_NEWNS)`. The test intentionally depends on interpreter parsing in the kernel exec path, not userland shells.
