# Research: sources/bpf-next/tools/testing/selftests/filesystems/statmount/Makefile

Source group: `group-004616-2603ebd6e391`
Grouped report: `Docs/researches/groups/group-004616-2603ebd6e391_research.md`

## `sources/bpf-next/tools/testing/selftests/filesystems/statmount/Makefile`
Purpose: build rules for statmount/listmount selftests.

Important symbols/configuration: `-Wall -O2 -g`, kernel/tools include paths, links `-lcap`; builds `statmount_test`, `statmount_test_ns`, `listmount_test`; only `statmount_test_ns` links `../utils.c`.

Dependencies: `../../lib.mk`, `../utils.c`.

Integration role: separates plain syscall ABI tests from namespace-aware tests needing userns helpers.

Risks: same libcap dependency caveat as other filesystem tests.

Study notes: build list maps directly to the three statmount/listmount coverage areas: ordering, base ABI, namespace ABI.
