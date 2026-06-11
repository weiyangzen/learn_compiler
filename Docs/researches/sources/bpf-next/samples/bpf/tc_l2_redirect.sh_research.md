# Research: sources/bpf-next/samples/bpf/tc_l2_redirect.sh

Source group: `group-004179-41e9019cf651`
Grouped report: `Docs/researches/groups/group-004179-41e9019cf651_research.md`

## `sources/bpf-next/samples/bpf/tc_l2_redirect.sh`
- Purpose: end-to-end shell test harness for TC L2-to-tunnel redirection samples, building namespaces, veth pairs, tunnels, routes, sysctls, and validating ping reachability.
- Key pieces: `config_common()` creates the two-netns topology and loads ingress TC programs; `l2_to_ipip()` and `l2_to_ip6tnl()` vary tunnel type and ingress vs egress redirect path; `cleanup()` restores `rp_filter`, IPv6 forwarding, IPv6 enablement, namespaces, links, and the pinned `tun_iface` map.
- Integration/risk/study notes: depends on `tc_l2_redirect_kern.o`, `tc_l2_redirect` userspace map updater, `ip`, `tc`, and root privileges; it writes global sysctls and assumes `/sys/fs/bpf/tc/globals/tun_iface` pinning behavior from tc’s loader; failures before cleanup can leave host networking state dirty.
