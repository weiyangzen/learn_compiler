# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/link_pinning.c

Source group: `group-004582-7f4687122bb5`
Grouped report: `Docs/researches/groups/group-004582-7f4687122bb5_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/link_pinning.c`
Purpose: tests link pin/open/unpin lifecycle and that pinning preserves attachment after original FD destruction. Important symbols are `test_link_pinning_subtest()`, pin path `/sys/fs/bpf/pinned_link_test`, `bpf_link__pin()/open()/unpin()`, and BSS fields `in/out` used to observe whether the link still fires. Dependencies: `test_link_pinning.skel.h`, BPFFS, and generic `bpf_program__attach()`. Risks/study notes: detach is allowed to lag, so the final validation polls many iterations looking for `out` to stop updating.
