# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/kprobe_multi_sleepable.c

Source group: `group-004593-6b059b8cebd6`
Grouped report: `Docs/researches/groups/group-004593-6b059b8cebd6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/kprobe_multi_sleepable.c`
Purpose: sleepability smoke test for `kprobe.multi`. The main program calls `bpf_copy_from_user()` using global `user_ptr`; a separate `fentry` target exists to trigger the path. Study note: the verifier classification of this attach type is the thing being exercised, not the copied data.
