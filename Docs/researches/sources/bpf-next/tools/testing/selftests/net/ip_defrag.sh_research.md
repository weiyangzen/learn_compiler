# Research: sources/bpf-next/tools/testing/selftests/net/ip_defrag.sh

Source group: `group-004646-afe0061f8e4d`
Grouped report: `Docs/researches/groups/group-004646-afe0061f8e4d_research.md`

## `sources/bpf-next/tools/testing/selftests/net/ip_defrag.sh`
- Purpose: shell wrapper that configures namespace/sysctls and runs multiple IPv4/IPv6 fragmentation and overlap scenarios, including nf_conntrack reassembly.
- Important symbols/configuration:
  - Loads `nf_defrag_ipv6`.
  - Creates one transient namespace, enables loopback, and sets low fragment timeouts plus large thresholds for both native IP defrag and netfilter conntrack defrag.
  - Runs `./ip_defrag` with `-4`, `-4o`, `-6`, `-6o`, then after adding an ip6tables conntrack rule, reruns IPv6 tests including permissive overlap mode `-6op`.
- Dependencies/integration:
  - Depends on `ip`, `sysctl`, `ip6tables`, `modprobe`, and the compiled `ip_defrag`.
- Risks/notes:
  - Uses `mktemp -u` for namespace naming.
  - Test semantics are split: shell handles sysctl/kernel-path selection; C binary handles payload integrity and timeout expectations.
