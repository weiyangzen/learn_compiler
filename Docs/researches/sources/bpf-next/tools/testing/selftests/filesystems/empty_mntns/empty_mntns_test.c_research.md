# Research: sources/bpf-next/tools/testing/selftests/filesystems/empty_mntns/empty_mntns_test.c

Source group: `group-004615-ee7883a0c04e`
Grouped report: `Docs/researches/groups/group-004615-ee7883a0c04e_research.md`

## `sources/bpf-next/tools/testing/selftests/filesystems/empty_mntns/empty_mntns_test.c`
Purpose: validates `UNSHARE_EMPTY_MNTNS` semantics via `unshare()`: support probing, flag combinations, capability gating, resulting single-mount topology, cwd reset, repeated unshare, `nullfs` root properties, and writable overmount via `tmpfs`.

Important symbols/configuration: `unshare_empty_mntns_supported()`, fixture `empty_mntns`, tests such as `basic`, `with_clone_newuser`, `many_source_mounts`, `cwd_reset`, `mount_properties`, `root_is_own_parent`, `overmount_tmpfs`, plus regression/control tests `invalid_flags`, `clone_newns_full_copy`, `other_ns_unaffected`.

Dependencies/integration: same shared helpers as the clone3 variant: `utils.h`, `wrappers.h`, `empty_mntns.h`, `statmount`, `listmount`, and new mount API syscalls. It covers the `unshare()` entrypoint specifically.

Risks/study notes: the user namespace case writes `/proc/self/{uid,gid}_map` manually instead of using shared helpers because ordering matters before mount namespace isolation. The comments around `nullfs` immutability and `ENOENT` are valuable ABI rationale.
