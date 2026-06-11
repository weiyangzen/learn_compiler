# Research: sources/bpf-next/net/sunrpc/socklib.h

Source group: `group-004145-32445d84fa23`
Grouped report: `Docs/researches/groups/group-004145-32445d84fa23_research.md`

## `sources/bpf-next/net/sunrpc/socklib.h`
- **Purpose:** Minimal internal header exposing the two shared socket helper entry points.
- **Important symbols:** `csum_partial_copy_to_xdr` and `xprt_sock_sendmsg`.
- **Integration role:** Used by SunRPC transport implementations that need shared skb-to-XDR receive logic and generic socket send logic.
- **Risk/study notes:** No policy here; the important context lives in `socklib.c`. The ABI surface is intentionally small.
