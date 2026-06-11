# Research: sources/bpf-next/samples/bpf/tcbpf1_kern.c

Source group: `group-004179-41e9019cf651`
Grouped report: `Docs/researches/groups/group-004179-41e9019cf651_research.md`

## `sources/bpf-next/samples/bpf/tcbpf1_kern.c`
- Purpose: classic TC sample showing header mutation helpers and redirect/clone-redirect actions.
- Key pieces: helper wrappers `set_ip_tos()`, `set_tcp_ip_src()`, and `set_tcp_dest_port()` update packet bytes and checksums using `bpf_l3_csum_replace()` / `bpf_l4_csum_replace()`; section `classifier` rewrites TCP packets; other sections demonstrate `bpf_redirect()` and `bpf_clone_redirect()` for xmit/recv semantics.
- Integration/risk/study notes: depends on `bpf_legacy.h` load helpers (`load_byte`, `load_word`, `load_half`) and old TC section naming; no explicit bounds checks are done before field reads, relying on skb access model and verifier support; `skb->ifindex + 1` is purely demonstrative and assumes a predictable neighboring device.
