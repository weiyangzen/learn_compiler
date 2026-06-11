# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/btf_skc_cls_ingress.c

Source group: `group-004580-a8af681ccda6`
Grouped report: `Docs/researches/groups/group-004580-a8af681ccda6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/btf_skc_cls_ingress.c`
Purpose: integration test for a TC ingress BPF program that inspects socket/request-socket state and syncookie generation across IPv4, IPv6, and dual-stack cases.

Important symbols/configuration: `prepare_netns()` creates a `clsact` ingress hook on loopback, enables specific TCP sysctls, and attaches `skel->progs.cls_ingress`. `run_test()` switches syncookie mode via `/proc/sys/net/ipv4/tcp_syncookies`, opens a listener, connects/accepts, and asserts BSS-observed fields like `listen_tp_sport`, `req_sk_sport`, `gen_cookie`, `recv_cookie`, and `mss`.

Dependencies/integration: depends on network namespace helpers, tc hook APIs, the generated skeleton, and sysctl access. The `tests[]` table enumerates the six scenarios.

Risks: heavily environment- and kernel-behavior-sensitive; loopback stack, syncookie config, and socket behavior must match expectations. Failures may stem from infrastructure, not logic.

Study notes: the C harness documents expected observable differences between request-socket handling with syncookies enabled versus disabled.
