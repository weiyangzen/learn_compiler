# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/metadata.c

Source group: `group-004583-bba6b4df3746`
Grouped report: `Docs/researches/groups/group-004583-bba6b4df3746_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/metadata.c`
- Purpose: validates BPF metadata exposure through skeleton rodata maps and whether the program already holds a reference to that map.
- Important symbols/config: `prog_holds_map()` inspects `bpf_prog_info.nr_map_ids` and compares against the rodata map’s ID; `test_metadata_unused()` and `test_metadata_used()` assert visible metadata values (`"foo"/1` vs `"bar"/2`) and that rebinding the rodata map with `bpf_prog_bind_map()` succeeds.
- Dependencies/integration: uses `metadata_unused.skel.h`, `metadata_used.skel.h`, and raw prog/map info syscalls.
- Risks/study notes: demonstrates that metadata can be inspected in userspace independent of whether the BPF program materially uses it; the naming suggests compiler/linker metadata-elision behavior is under test.
