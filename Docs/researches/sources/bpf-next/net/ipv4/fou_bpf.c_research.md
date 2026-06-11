# Research: sources/bpf-next/net/ipv4/fou_bpf.c

Source group: `group-004064-650bb1264e15`
Grouped report: `Docs/researches/groups/group-004064-650bb1264e15_research.md`

## `sources/bpf-next/net/ipv4/fou_bpf.c`
- Purpose: exposes unstable TC-BPF kfuncs for setting and reading FOU/GUE encapsulation metadata attached to `skb` tunnel state.
- Important symbols: `struct bpf_fou_encap` carries UDP source/destination ports; `enum bpf_fou_encap_type` selects FOU vs GUE; `bpf_skb_set_fou_encap()` and `bpf_skb_get_fou_encap()` are the only helpers; `register_fou_bpf()` publishes them for `BPF_PROG_TYPE_SCHED_CLS`.
- Dependencies/config: depends on `skb_tunnel_info()` and BTF kfunc registration (`BTF_KFUNCS_START`, `register_btf_kfunc_id_set()`); intended to be used after `bpf_skb_set_tunnel_key()` on collect-metadata tunnel devices.
- Integration role: gives TC programs a narrow control surface to steer `ipip` collect-metadata encapsulation into FOU/GUE without adding stable UAPI.
- Risks/study notes: `set` fails if tunnel metadata is missing or not TX-mode, but an unknown `type` silently sets `TUNNEL_ENCAP_NONE`; it only fills ports/type and conditionally ORs checksum flag, so callers must understand existing `info->encap` state; `get` returns ports only, not type/flags.
