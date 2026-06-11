# Research: sources/bpf-next/include/net/ipcomp.h

Source group: `group-003834-3d488ba2ccbd`
Grouped report: `Docs/researches/groups/group-003834-3d488ba2ccbd_research.md`

## `sources/bpf-next/include/net/ipcomp.h`
Small interface for IP Payload Compression within XFRM: declares `ipcomp_input`, `ipcomp_output`, state init/destroy, and a helper to fetch the IPCOMP header from skb transport header. Dependencies are limited to skbuff and XFRM/netlink forward declarations, so the header is purely an API surface between xfrm and IPCOMP implementation. Risk is low but the transport-header assumption in `ip_comp_hdr()` means callers must have parsed/pulled headers correctly; study with the surrounding XFRM state machine, not in isolation.
