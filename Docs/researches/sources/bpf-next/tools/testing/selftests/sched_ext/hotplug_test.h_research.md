# Research: sources/bpf-next/tools/testing/selftests/sched_ext/hotplug_test.h

Source group: `group-004666-2d76afdbae23`
Grouped report: `Docs/researches/groups/group-004666-2d76afdbae23_research.md`

## `sources/bpf-next/tools/testing/selftests/sched_ext/hotplug_test.h`
Purpose: shared bit definitions for BPF/userspace interpretation of custom hotplug exit reasons. Key symbols: `HOTPLUG_EXIT_RSN`, `HOTPLUG_ONLINING`. Integration: small ABI header tied to `UEI_REPORT()` expectations. Study note: only low bits are custom; they are ORed with generic SCX exit codes.
