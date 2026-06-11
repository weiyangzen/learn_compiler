# Research: sources/bpf-next/tools/testing/selftests/net/arp_ndisc_evict_nocarrier.sh

Source group: `group-004639-514618ee4fb8`
Grouped report: `Docs/researches/groups/group-004639-514618ee4fb8_research.md`

## `sources/bpf-next/tools/testing/selftests/net/arp_ndisc_evict_nocarrier.sh`
Tests `{arp,ndisc}_evict_nocarrier` sysctls for IPv4 and IPv6 neighbor cache eviction after link carrier loss. It sets up veth topologies, establishes ARP/ND entries, toggles per-interface or `all.*` sysctls, forces peer-down/NOCARRIER, and checks whether neighbor entries persist. Dependencies are root privileges, namespaces, sysctl, ping, and helper functions from `lib.sh`. Study note: the IPv4 and IPv6 halves use different namespace patterns; the test is sensitive to distro/network policy quirks, as the script already hints.
