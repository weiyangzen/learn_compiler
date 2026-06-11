# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/lwt_redirect.c

Source group: `group-004583-bba6b4df3746`
Grouped report: `Docs/researches/groups/group-004583-bba6b4df3746_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/lwt_redirect.c`
- Purpose: namespace-isolated regression suite for `lwt_xmit` redirect programs, testing both normal redirect delivery and “don’t crash” failure cases.
- Important symbols/config: sets up two LWT routes (`CIDR_TO_INGRESS`, `CIDR_TO_EGRESS`) pointing at sections chosen by `INGRESS_SEC()`/`EGRESS_SEC()`, uses ping destination’s last octet as target ifindex, and validates capture via tap/tun FD or packet socket.
- Dependencies/integration: uses `lwt_helpers.h`, `open_tuntap()`, raw object `test_lwt_redirect.bpf.o`, and a dedicated thread to isolate namespace effects.
- Risks/study notes: explicit warning that tests may crash the kernel; “success” for several cases means only surviving device-down/carrier-down situations, not receiving packets.
