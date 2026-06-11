# Research: sources/bpf-next/net/xfrm/espintcp.c

Source group: `group-004159-efb8953afefa`
Grouped report: `Docs/researches/groups/group-004159-efb8953afefa_research.md`

## `sources/bpf-next/net/xfrm/espintcp.c`
- Purpose: implements ESP-in-TCP as a TCP ULP, splitting inbound TCP byte streams into ESP payloads versus IKE/non-ESP control messages and wrapping outbound writes with the 2-byte length framing.
- Important symbols: `espintcp_rcv` parses framed messages and dispatches to `handle_nonesp` or `handle_esp`; `espintcp_parse` is the `strparser` length callback; `espintcp_sendmsg` and `espintcp_recvmsg` replace socket ops; `espintcp_push_skb`/`espintcp_queue_out` expose outbound data-path helpers; `tcp_is_ulp_esp` is exported for detection.
- Dependencies: tightly coupled to `strparser`, TCP internals, `sk_msg`, `xfrm4_rcv_encap`/`xfrm6_rcv_encap`, and `espintcp_ctx`/helpers from `<net/espintcp.h>`.
- Integration role: dynamically swaps `sk->sk_prot`, `socket->ops`, and key callbacks in `espintcp_init_sk`, then restores/tears down via `espintcp_close`/`espintcp_destruct`; inbound ESP packets re-enter the normal XFRM receive path.
- Risks: heavy callback/proto replacement makes lifetime and concurrency correctness critical; partial-send state lives in `ctx->partial`, so `MSG_DONTWAIT`, `EAGAIN`, and workqueue-driven retries are subtle; `sk_user_data` incompatibility blocks sockmap use.
- Study notes: trace `build_protos`, `espintcp_push_msgs`, and the `encap_type == TCP_ENCAP_ESPINTCP` receive path together to understand how TCP framing is stripped before standard ESP handling resumes.
