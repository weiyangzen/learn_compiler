# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/sock_ops_get_sk.c

Source group: `group-004585-dc1c0ba38155`
Grouped report: `Docs/researches/groups/group-004585-dc1c0ba38155_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/sock_ops_get_sk.c`
- Purpose: regression test for `SOCK_OPS_GET_SK` / `SOCK_OPS_GET_FIELD` behavior in `BPF_CGROUP_SOCK_OPS`, specifically same-register and different-register cases.
- Important symbols/configuration: `run_sock_ops_test()` attaches one sockops program, triggers a TCP handshake, then subtests inspect BSS flags like `null_seen`, `bug_detected`, `field_null_seen`, and `diff_reg_bug_detected`.
- Dependencies: `sock_ops_get_sk.skel.h`, cgroup helpers, `network_helpers.h`, and TCP loopback connection setup.
- Integration role: narrow bug regression harness; BPF side detects whether helper/macros mishandle a `TCP_NEW_SYN_RECV` socket where `is_fullsock == 0`.
- Risks: only handshake-triggered path is tested; if the kernel state machine changes around `TCP_NEW_SYN_RECV`, expectations may need adjustment.
- Study notes: the source comment explicitly points to the paired BPF file for the bug description, so this C file is mainly the trigger/assert harness.
