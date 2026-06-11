# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/xfrm_info.c

Source group: `group-004590-e88cb5a2d521`
Grouped report: `Docs/researches/groups/group-004590-e88cb5a2d521_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/xfrm_info.c`
- Purpose: tests TC BPF interaction with XFRM interface metadata (`if_id`) across a three-namespace IPsec tunnel topology.
- Important symbols/config: `config_underlay()` creates NS0/NS1/NS2 veth underlay; `setup_xfrm_tunnel*()` installs xfrm states/policies with distinct `if_id`s; `setup_xfrmi_external_dev()` creates an external-mode `ipsec0` via raw netlink; `_test_xfrm_info()` attaches ingress/egress TC programs to `ipsec0` and verifies that ping responses carry the requested `if_id`.
- Dependencies/integration: depends on `xfrm_info.skel.h`, raw rtnetlink message building, TC attach APIs, and shell `ip xfrm` configuration.
- Risks/study notes: useful for studying external xfrmi configuration without relying on newer `iproute2` syntax; this is topology-heavy and sensitive to kernel XFRM support.
