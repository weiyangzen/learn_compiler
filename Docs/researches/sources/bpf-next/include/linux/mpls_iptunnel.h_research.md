# Research: sources/bpf-next/include/linux/mpls_iptunnel.h

Source group: `group-003788-99ed5c8cc96b`
Grouped report: `Docs/researches/groups/group-003788-99ed5c8cc96b_research.md`

## `sources/bpf-next/include/linux/mpls_iptunnel.h`
- Thin wrapper exposing the MPLS IP-tunnel UAPI definitions to in-kernel users.
- Important symbols: only the include of `uapi/linux/mpls_iptunnel.h`.
- Integration role: keeps kernel users on the same structure/constant definitions used by netlink/userspace.
- Risks/study notes: essentially ABI forwarding; any layout change is UAPI-sensitive.
