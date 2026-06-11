# Research: sources/bpf-next/tools/testing/selftests/filesystems/empty_mntns/empty_mntns.h

Source group: `group-004615-ee7883a0c04e`
Grouped report: `Docs/researches/groups/group-004615-ee7883a0c04e_research.md`

## `sources/bpf-next/tools/testing/selftests/filesystems/empty_mntns/empty_mntns.h`
Purpose: shared constants and a tiny helper for empty mount namespace tests.

Important symbols/configuration: fallback definitions for `UNSHARE_EMPTY_MNTNS` and `CLONE_EMPTY_MNTNS`; inline `count_mounts()` implemented with `listmount(LSMT_ROOT, ...)`. Includes `../statmount/statmount.h`.

Dependencies/integration: centralizes ABI flag values so tests can compile even if system headers lag kernel support. It is the common header for both `unshare` and `clone3` empty-mntns tests.

Risks/study notes: `count_mounts()` relies on a fixed `uint64_t list[4096]` buffer; enough for test scenarios but not a general-purpose helper.
