# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/router_broadcast.sh

Source group: `group-004644-6a76c242f0f2`
Grouped report: `Docs/researches/groups/group-004644-6a76c242f0f2_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/router_broadcast.sh`
Purpose: tests IPv4 directed-broadcast forwarding behavior under `bc_forwarding` sysctls.

Important symbols/configuration: three VRF-scoped hosts connect to a 3-interface router; `bc_forwarding_disable/enable/restore()` manipulate `net.ipv4.conf.{all,$rp1,$rp2}.bc_forwarding`. `ping_test_from()` uses broadcast ping and greps for expected responder IPs.

Dependencies: `lib.sh` for VRF setup, sysctl save/restore, ping helpers. Uses raw `sysctl_set`/`sysctl_restore` behavior from the harness.

Integration role: verifies router behavior for directed broadcast, limited broadcast, and same-subnet broadcast across multiple interfaces.

Risks/study notes: the test intentionally distinguishes “reply from router itself” vs “forwarded reply from remote host”; `icmp_echo_ignore_broadcasts` is temporarily disabled globally, so cleanup correctness matters.
