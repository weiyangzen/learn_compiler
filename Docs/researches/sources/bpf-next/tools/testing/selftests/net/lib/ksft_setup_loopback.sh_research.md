# Research: sources/bpf-next/tools/testing/selftests/net/lib/ksft_setup_loopback.sh

Source group: `group-004647-ad24ca4d81b8`
Grouped report: `Docs/researches/groups/group-004647-ad24ca4d81b8_research.md`

## `sources/bpf-next/tools/testing/selftests/net/lib/ksft_setup_loopback.sh`
Hardware-loopback environment bootstrapper for tests that need a real NIC but isolated endpoints: it enables NIC loopback, tweaks GRO/IRQ sysfs knobs, creates server/client macvlan interfaces in dedicated namespaces, exports `NETIF`/`REMOTE_*` variables, and finally runs the target command in the server namespace. It depends on a real `NETIF`, `ethtool`, `ip netns`, sysfs knobs `gro_flush_timeout` and `napi_defer_hard_irqs`, and assumes the test understands the exported environment. Risks: destructive device reconfiguration on the chosen interface, reliance on driver loopback support, and cleanup failure leaving altered NIC settings behind. Study note: unlike historical setup helpers, this intentionally hides the physical device behind per-namespace macvlans.
