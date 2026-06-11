# Research: sources/bpf-next/include/linux/skmsg.h

Source group: `group-003812-1e35eff4f3e3`
Grouped report: `Docs/researches/groups/group-003812-1e35eff4f3e3_research.md`

## `sources/bpf-next/include/linux/skmsg.h`
- **Purpose:** BPF sockmap/sockhash message-path definitions for stream/message parsing, verdicting, redirection, and queued ingress message handling.
- **Important symbols/configuration:** `struct sk_msg_sg`, `struct sk_msg`, `struct sk_psock_progs`, `struct sk_psock`, `enum __sk_action`, `enum sk_psock_state_bits`, ring-iteration helpers (`sk_msg_iter_*`), queue helpers (`sk_psock_queue_msg()`, `sk_psock_dequeue_msg()`), refcount helpers (`sk_psock_get()/put()`), and redirection flags for `_sk_redir` under `CONFIG_NET_SOCK_MSG`. `CONFIG_BPF_STREAM_PARSER` gates `strparser` integration.
- **Dependencies:** BPF core (`struct bpf_prog`, `struct bpf_link`, `struct bpf_map`), `sk_buff`, scatterlists, TCP/socket internals, and `strparser`.
- **Integration role:** Provides the shared data model between BPF stream/message programs and socket transport code. `sk_psock` stores program attachments, callback overrides, ingress queues, corked messages, and work scheduling state.
- **Risks:** Several concurrency domains overlap: RCU user-data lookup (`sk_psock()`), `refcnt`, `ingress_lock`, callback lock, delayed work, and socket protocol replacement. The scatter-gather ring is wraparound-based (`start/curr/end`) and easy to misuse. UAPI compatibility note says `struct sk_msg_sg` must remain first in `struct sk_msg`.
- **Study notes:** Focus on how `sk_msg` models payload as SG segments plus copy bitmap, then how `sk_psock` queues/messages/verdicts interact with BPF hooks and redirected sockets.
