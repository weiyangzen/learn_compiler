# Research: sources/bpf-next/tools/testing/selftests/filesystems/empty_mntns/Makefile

Source group: `group-004615-ee7883a0c04e`
Grouped report: `Docs/researches/groups/group-004615-ee7883a0c04e_research.md`

## `sources/bpf-next/tools/testing/selftests/filesystems/empty_mntns/Makefile`
Purpose: build rules for three empty-mount-namespace tests.

Important symbols/configuration: `TEST_GEN_PROGS := empty_mntns_test overmount_chroot_test clone3_empty_mntns_test`, extra `LDLIBS += -lcap`, and explicit dependencies on `../utils.c`.

Dependencies/integration: `$(KHDR_INCLUDES)` and `$(TOOLS_INCLUDES)` indicate reliance on helper headers and syscall wrappers from neighboring filesystem selftests.

Risks/study notes: the explicit object dependencies show these tests share helper logic instead of duplicating namespace/capability code.
