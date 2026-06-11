# Research: sources/bpf-next/net/core/skmsg.c

Source group: `group-004052-0b381d9c67fc`
Grouped report: `Docs/researches/groups/group-004052-0b381d9c67fc_research.md`

## `sources/bpf-next/net/core/skmsg.c`
Purpose: implements `sk_msg` and `sk_psock` support for BPF socket map/message redirection paths, including scatter-gather message allocation/cloning/trimming, ingress queuing, backlog processing, verdict/parser program integration, and redirect/pass/drop handling for SK_MSG/SK_SKB/TCP-BPF/TLS paths.

Important symbols/configuration:
- `sk_msg` buffer management: `sk_msg_alloc()`, `sk_msg_clone()`, `sk_msg_trim()`, `sk_msg_free*()`, `sk_msg_return*()`, `sk_msg_zerocopy_from_iter()`, `sk_msg_memcopy_from_iter()`.
- Ingress receive path: `__sk_msg_recvmsg()`, `sk_msg_recvmsg()`, `sk_msg_is_readable()`, `sk_psock_skb_ingress_enqueue()`, `sk_psock_skb_ingress()`, `sk_psock_skb_ingress_self()`.
- `sk_psock` lifecycle/workqueue: `sk_psock_init()`, `sk_psock_drop()`, `sk_psock_destroy()`, `sk_psock_backlog()`, `sk_psock_stop()`, `sk_psock_link_pop()`.
- Verdict/parser integration: `sk_psock_msg_verdict()`, `sk_psock_skb_redirect()`, `sk_psock_verdict_apply()`, `sk_psock_tls_strp_read()`, `sk_psock_verdict_recv()`.
- Optional parser path under `CONFIG_BPF_STREAM_PARSER`: `sk_psock_init_strp()`, `sk_psock_start_strp()`, `sk_psock_stop_strp()`, `sk_psock_strp_read()`, `sk_psock_strp_parse()`, `sk_psock_strp_data_ready()`.
- Non-parser verdict-only path: `sk_psock_start_verdict()`, `sk_psock_stop_verdict()`, `sk_psock_verdict_data_ready()`.

Dependencies and integration role:
- Depends on `linux/skmsg.h`, `linux/skbuff.h`, scatterlists, socket memory/page-frag helpers, TCP/TLS hooks, tracepoints, and BPF program execution (`bpf_prog_run_pin_on_cpu`).
- Bridges packet buffers (`skb`) and message SG state (`sk_msg`) for socket-map redirection and receive delivery.
- Hooks socket callbacks/proto operations: saves/restores protocol callbacks, replaces `sk_data_ready`/`sk_write_space`, schedules backlog work, and uses `read_skb`/`sendmsg` style transport interfaces.
- Integrates with TLS receive verdicts and TCP stream parser framing, including “self-ingress” cases where data is redirected back into the same socket context.

Risks:
- Ring-buffer SG indexing is subtle: `start/end/curr/copybreak` and iterator macros must stay consistent across trim/free/clone/recv operations.
- Memory accounting is split between socket write memory, receive memory, `sk_mem_charge/uncharge`, page refs, and skb ownership; the code distinguishes `msg->skb`-owned memory from page-owned `sk_msg` memory.
- Backlog/retry behavior depends on state bits and delayed work; `-EAGAIN` preserves partial `len/off` state and requeues redirect metadata.
- Redirect correctness depends on BPF verdict plus redirect target bookkeeping; missing redirect target is treated as program bug and hard-fails.
- Callback replacement and teardown are concurrency-sensitive: RCU lookup, `sk_callback_lock`, refcounted `sk_psock`, RCU work destruction, and socket lifetime synchronization.

Study notes:
- Separate the file into two layers: `sk_msg` SG memory primitives first, `sk_psock` orchestration second.
- The most important control flow is `skb` verdict -> `__SK_PASS/__SK_REDIRECT/__SK_DROP` -> either ingress queue, socket send, or drop/error.
- `sk_psock_backlog()` is the key deferred execution loop; `__sk_msg_recvmsg()` is the key consumer path.
- Parser-enabled and parser-disabled paths share the same verdict/redirection concepts but differ in how packet boundaries are produced.
