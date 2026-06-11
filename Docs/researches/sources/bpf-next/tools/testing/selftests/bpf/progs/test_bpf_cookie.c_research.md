# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_bpf_cookie.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_bpf_cookie.c`
Attachment-cookie coverage across many program types: kprobe, kretprobe, uprobe, uretprobe, tracepoint, perf event, raw tracepoint, tp_btf, fentry, fexit, fmod_ret, and LSM. `update()` ORs `bpf_get_attach_cookie(ctx)` into per-hook globals for `my_tid`; the role is end-to-end validation of cookie plumbing.
