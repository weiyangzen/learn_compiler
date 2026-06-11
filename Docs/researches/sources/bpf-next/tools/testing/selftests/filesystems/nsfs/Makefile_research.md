# Research: sources/bpf-next/tools/testing/selftests/filesystems/nsfs/Makefile

Source group: `group-004615-ee7883a0c04e`
Grouped report: `Docs/researches/groups/group-004615-ee7883a0c04e_research.md`

## `sources/bpf-next/tools/testing/selftests/filesystems/nsfs/Makefile`
Purpose: build manifest for nsfs-related tests.

Important symbols/configuration: `TEST_GEN_PROGS := owner pidns iterate_mntns`, with `CFLAGS := -Wall -Werror`.

Dependencies/integration: uses the shared selftests make framework without extra libraries. `-Werror` makes code cleanliness part of the build contract here.

Risks/study notes: stricter warning policy than many sibling makefiles.
