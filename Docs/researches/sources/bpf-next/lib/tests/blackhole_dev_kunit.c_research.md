# Research: sources/bpf-next/lib/tests/blackhole_dev_kunit.c

Source group: `group-003985-dd3ddbb1e1b3`
Grouped report: `Docs/researches/groups/group-003985-dd3ddbb1e1b3_research.md`

## `sources/bpf-next/lib/tests/blackhole_dev_kunit.c`
- Purpose: smoke test for the network stack’s `blackhole_netdev` by constructing an IPv6/UDP skb and transmitting it.
- Important symbols/config: `SKB_SIZE`, `HEAD_SIZE`, `TAIL_SIZE`, `UDP_PORT`; test entry is `test_blackholedev()`.
- Dependencies: skb/netdevice headers, IPv6/UDP structures, `alloc_skb()`, `skb_push()`, `skb_set_*_header()`, and `dev_queue_xmit()`.
- Integration role: regression guard against crashes when the stack handles packets whose `skb->dev` is the blackhole device.
- Risks: success criterion is only `NET_XMIT_SUCCESS` plus “no crash”; packet contents are synthetic and minimal; behavior depends on global `blackhole_netdev` availability from net subsystem init.
- Study notes: useful as an example of hand-building a kernel skb with transport/network/mac headers in reverse order.
