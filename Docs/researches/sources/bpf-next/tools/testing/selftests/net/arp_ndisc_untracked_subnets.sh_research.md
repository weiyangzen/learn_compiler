# Research: sources/bpf-next/tools/testing/selftests/net/arp_ndisc_untracked_subnets.sh

Source group: `group-004639-514618ee4fb8`
Grouped report: `Docs/researches/groups/group-004639-514618ee4fb8_research.md`

## `sources/bpf-next/tools/testing/selftests/net/arp_ndisc_untracked_subnets.sh`
Validates router acceptance of gratuitous ARP and untracked neighbor advertisements under varying `arp_accept` and `accept_untracked_na` settings. IPv4 uses `arping -A -U`; IPv6 uses namespace-local TC flower filters to observe unsolicited NAs and checks neighbor table state under same-subnet vs different-subnet inputs. Dependencies include `ip`, `tc`, `arping`, `tcpdump`, root privileges, and `lib.sh`. Integration role is neighbor-discovery policy verification; study note: the script mutates global shell vars like `HOST_ADDR[_V6]`, so reading flow carefully matters.
