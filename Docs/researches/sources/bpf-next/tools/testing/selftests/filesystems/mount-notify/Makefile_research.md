# Research: sources/bpf-next/tools/testing/selftests/filesystems/mount-notify/Makefile

Source group: `group-004615-ee7883a0c04e`
Grouped report: `Docs/researches/groups/group-004615-ee7883a0c04e_research.md`

## `sources/bpf-next/tools/testing/selftests/filesystems/mount-notify/Makefile`
Purpose: build rules for mount-notify fanotify tests in host and user-namespace variants.

Important symbols/configuration: `TEST_GEN_PROGS := mount-notify_test mount-notify_test_ns`, `LDLIBS += -lcap`, and explicit `../utils.c` dependencies.

Dependencies/integration: requires tools and capability helpers because the tests exercise fanotify mount namespace marks and namespace setup.

Risks/study notes: no unusual logic beyond explicit shared-source linkage.
