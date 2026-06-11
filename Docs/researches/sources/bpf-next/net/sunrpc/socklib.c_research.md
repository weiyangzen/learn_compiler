# Research: sources/bpf-next/net/sunrpc/socklib.c

Source group: `group-004145-32445d84fa23`
Grouped report: `Docs/researches/groups/group-004145-32445d84fa23_research.md`

## `sources/bpf-next/net/sunrpc/socklib.c`
- **Purpose:** Shared socket/XDR helpers for copying receive data from `sk_buff`s into `xdr_buf`s and sending `xdr_buf` contents out through sockets.
- **Important symbols:** `csum_partial_copy_to_xdr`, `xdr_partial_copy_from_skb`, `xdr_skb_read_bits`, `xprt_sock_sendmsg`, `xprt_send_kvec`, `xprt_send_pagedata`, `xprt_send_rm_and_kvec`.
- **Receive path detail:** `xdr_partial_copy_from_skb` walks head/pages/tail of an `xdr_buf`, optionally allocating sparse pages and optionally accumulating checksum state while copying.
- **Send path detail:** `xprt_sock_sendmsg` handles record markers for stream RPC (`rpc_fraghdr marker`), partial sends via `base`, and the three-part `xdr_buf` layout (head/pages/tail).
- **Dependencies/integration:** Depends on kernel socket APIs, `sk_buff` checksum helpers, and the SunRPC `xdr_buf` layout. This is low-level infrastructure used by transport implementations rather than policy code.
- **Risk points:** Partial-send accounting is subtle: callers must use `sent_p` and `base` correctly to resume. Sparse-page receive allocation can fail partway through and returns partial progress. Checksum validation can reject otherwise copied data.
- **Study notes:** Read this alongside `socklib.h` and transport code that supplies `xdr_buf`s; the head/pages/tail split explains most of the complexity.
