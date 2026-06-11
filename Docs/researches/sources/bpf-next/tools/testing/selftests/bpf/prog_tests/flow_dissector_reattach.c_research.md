# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/flow_dissector_reattach.c

Source group: `group-004582-7f4687122bb5`
Grouped report: `Docs/researches/groups/group-004582-7f4687122bb5_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/flow_dissector_reattach.c`
Purpose: exercises attach/detach/replace/query semantics for flow-dissector programs through both `bpf_prog_attach` and netns links. Key helpers are `query_attached_prog_id()`, `load_prog()`, `query_prog_id()`, `unshare_net()`, and the battery of `test_*` cases around `bpf_link_update()` and `bpf_link_get_info_by_fd()`. Dependencies: raw BPF syscalls/libbpf, network namespaces, and simple one-instruction test programs. Risks/study notes: there is an apparent typo/bug in `test_link_create_link_create()` using `link`/`err` instead of `link1`; otherwise the file is mainly an errno-contract suite (`EEXIST`, `E2BIG`, `EINVAL`, `EPERM`, `ENOLINK`, `EBADF`).
