# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/build_id.c

Source group: `group-004580-a8af681ccda6`
Grouped report: `Docs/researches/groups/group-004580-a8af681ccda6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/build_id.c`
Purpose: tests `bpf_get_stack()`-style build ID collection behavior for resident versus paged-out text and for sleepable uprobes.

Important symbols/configuration: `subtest_nofault()` attaches `uprobe_nofault`, triggers helper binary `./uprobe_multi` in paged-in/out modes, and inspects `skel->bss->stack_nofault`. `subtest_sleepable()` does the same for `uprobe_sleepable`. `build_id` is preloaded with `read_build_id("uprobe_multi", ...)`.

Dependencies/integration: depends on the `test_build_id` skeleton and external helper executable `uprobe_multi`. `print_stack()` is diagnostic only.

Risks: relies on paging state and external command behavior. Expected distinction is `BPF_STACK_BUILD_ID_VALID` vs `BPF_STACK_BUILD_ID_IP` for nofault mode when build ID pages are unavailable.

Study notes: the visible logic documents the intended kernel contract difference between nofault and sleepable stack build-ID collection.
