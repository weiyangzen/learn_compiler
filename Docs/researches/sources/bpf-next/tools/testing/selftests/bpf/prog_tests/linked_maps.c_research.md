# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/linked_maps.c

Source group: `group-004583-bba6b4df3746`
Grouped report: `Docs/researches/groups/group-004583-bba6b4df3746_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/linked_maps.c`
- Purpose: validates linked BPF objects/maps behavior by loading and attaching `linked_maps` and checking exported `.bss` outputs after a syscall trigger.
- Important symbols/config: `test_linked_maps()` expects `output_first1 == 2000`, `output_second1 == 2`, and `output_weak1 == 2`, implying link-time symbol resolution/order is the property under test.
- Dependencies/integration: depends on `linked_maps.skel.h`, `linked_maps__open_and_load()`, `linked_maps__attach()`, and `SYS_getpgid` as the runtime trigger.
- Risks/study notes: extremely compact test, so most semantics live in the BPF object; host-side value checks are the only visible contract.
