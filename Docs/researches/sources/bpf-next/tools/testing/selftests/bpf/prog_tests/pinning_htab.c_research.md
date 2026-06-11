# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/pinning_htab.c

Source group: `group-004584-f63e87fa8ca4`
Grouped report: `Docs/researches/groups/group-004584-f63e87fa8ca4_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/pinning_htab.c`
- Purpose: minimal check that selected hash-map variants can be pinned and unpinned successfully.
- Key symbols/config: `unpin_map()` opens/loads `test_pinning_htab`, finds a named map, pins it to a supplied path, then unpins it; `test_pinning_htab()` runs subtests for `timer_prealloc` and `timer_no_prealloc`.
- Dependencies/integration: `test_pinning_htab.skel.h`, libbpf map lookup/pin/unpin APIs.
- Risks/study notes: focused smoke test only; it does not inspect map identity or reuse, just operation success across map configuration variants.
