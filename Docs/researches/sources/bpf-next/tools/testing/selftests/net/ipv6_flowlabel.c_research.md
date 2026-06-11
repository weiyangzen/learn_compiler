# Research: sources/bpf-next/tools/testing/selftests/net/ipv6_flowlabel.c

Source group: `group-004646-afe0061f8e4d`
Grouped report: `Docs/researches/groups/group-004646-afe0061f8e4d_research.md`

## `sources/bpf-next/tools/testing/selftests/net/ipv6_flowlabel.c`
- Purpose: datapath test for `IPV6_FLOWINFO` ancillary data on send and receive, including auto-flowlabel behavior, ping sockets, and `IPV6_FLOWINFO_SEND`.
- Important symbols/configuration:
  - Global knobs: `cfg_label`, `use_ping`, `use_flowinfo_send`.
  - `flowlabel_get()` provisions a label through `IPV6_FLOWLABEL_MGR` before datapath testing.
  - `do_send()` optionally attaches an `IPV6_FLOWINFO` cmsg or uses `sin6_flowinfo` when `IPV6_FLOWINFO_SEND` is enabled.
  - `do_recv()` validates received flowlabel cmsg and payload.
  - `get_autoflowlabel_enabled()` reads `/proc/sys/net/ipv6/auto_flowlabels`.
- Dependencies/integration:
  - Used by `ipv6_flowlabel.sh`; runs in a dedicated namespace to avoid label DB conflicts.
  - Uses loopback IPv6 UDP or ICMPv6 ping sockets.
- Risks/notes:
  - For ping-socket mode, sender and receiver share one socket (`fdr = fdt`), which intentionally changes normal send/recv structure.
  - Behavior depends on global sysctls (`auto_flowlabels`, `flowlabel_reflect`, `ping_group_range`) that the wrapper script sets per case.
  - Useful study point: difference between explicit send cmsg flowlabeling and kernel-assigned auto-flowlabels.
