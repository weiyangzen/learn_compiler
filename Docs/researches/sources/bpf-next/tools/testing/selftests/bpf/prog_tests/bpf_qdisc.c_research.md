# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/bpf_qdisc.c

Source group: `group-004578-bd51568a608a`
Grouped report: `Docs/researches/groups/group-004578-bd51568a608a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/bpf_qdisc.c`
- Purpose: tests BPF qdisc struct_ops registration and qdisc attachment through tc hook APIs, including default-qdisc behavior.
- Important symbols: `do_test()`, `test_fifo()`, `test_fq()`, `test_qdisc_attach_to_mq()`, `test_qdisc_attach_to_non_root()`, `test_incompl_ops()`, `test_default_qdisc_attach_to_mq()`.
- Dependencies/config: uses tc hook configuration with `attach_point = BPF_TC_QDISC`, custom qdisc names (`bpf_fifo`, `bpf_fq`), shelling out to `ip`/`tc`, and skeletons for working and intentionally incomplete qdisc ops.
- Integration role: covers both data-path exercise via `send_recv_data()` and control-plane validation for attach restrictions, mq parent support, and sysctl-driven default qdisc instantiation.
- Risks/study notes: depends on real netdev/qdisc tooling and root privileges. The “default qdisc” test mutates `/proc/sys/net/core/default_qdisc` and must restore it.
