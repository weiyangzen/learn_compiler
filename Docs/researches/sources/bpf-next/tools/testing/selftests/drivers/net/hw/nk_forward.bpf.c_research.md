# Research: sources/bpf-next/tools/testing/selftests/drivers/net/hw/nk_forward.bpf.c

Source group: `group-004610-d1991a32906b`
Grouped report: `Docs/researches/groups/group-004610-d1991a32906b_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/hw/nk_forward.bpf.c`
Purpose: tiny tc ingress BPF program that redirects IPv6 traffic for a configured prefix into a netkit peer device. Important symbols are volatile `.bss` globals `netkit_ifindex` and `ipv6_prefix`, `v6_p64_equal()` which matches only the first 64 bits of destination address, and `bpf_redirect_peer()`. Dependencies are tc BPF attach context, kernel BPF helpers, and userspace population of `.bss`; integration role is packet steering glue for `NetDrvContEnv` container/netns tests. Risks/study notes: only first half of the IPv6 prefix is checked, only IPv6 is handled, and the `.bss` layout is assumed by the Python loader when writing `ipv6_prefix + ifindex`.
