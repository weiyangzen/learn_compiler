# Research: sources/bpf-next/net/bluetooth/bnep/core.c

Source group: `group-004030-bdfc26e042e1`
Grouped report: `Docs/researches/groups/group-004030-bdfc26e042e1_research.md`

## `sources/bpf-next/net/bluetooth/bnep/core.c`
- Purpose: Main BNEP session engine: session lifecycle, control-message handling, frame RX/TX translation, connection add/delete/info APIs, and module init.
- Important symbols: `bnep_add_connection`, `bnep_del_connection`, `bnep_rx_frame`, `bnep_tx_frame`, `bnep_session` kthread, filter handlers `bnep_ctrl_set_netfilter`/`bnep_ctrl_set_mcfilter`.
- Dependencies: BNEP socket layer, netdevice layer, L2CAP-backed connected sockets, optional filter configs.
- Integration role: Converts between Ethernet frames and BNEP packets on a per-session kernel thread. Also backs the ioctl control plane exposed by `sock.c`.
- Risks: Session concurrency depends on `bnep_session_sem`, socket queues, and a dedicated kthread per session. RX parsing is length-sensitive and manually pulls variable-format frames/extensions. TX path frees skb regardless of send result. Session teardown sets `sk_err = EUNATCH` to wake user space, which is a policy choice callers must understand.
- Study notes: Address orientation in `s->eh` is intentionally “RX perspective”, so TX compression checks look inverted at first glance. `BNEP_SETUP_RESPONSE` and `BNEP_SETUP_RSP_SENT` bits gate one-time setup success responses.
