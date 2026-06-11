# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_tunnel_kern.c

Source group: `group-004597-61bb9661a85a`
Grouped report: `Docs/researches/groups/group-004597-61bb9661a85a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_tunnel_kern.c`
- Purpose/integration: broad tunnel-helper/kfunc selftest covering GRE, ERSPAN, VXLAN, Geneve, IPIP, IPv6 tunnels, FOU/GUE encap metadata, XFRM state lookup, and XDP-side XFRM access.
- Key symbols/deps/risks: `local_ip_map`, many `*_set_tunnel`/`*_get_tunnel` TC programs, `veth_set_outer_dst`, XFRM globals, and XDP program `xfrm_get_state_xdp()`. It exercises many kernel-facing ABIs (`bpf_skb_set/get_tunnel_*`, `bpf_skb_set/get_fou_encap`, `bpf_skb_get_xfrm_state`, XDP dynptr helpers, ksyms); visible `ERSPAN_V1` branches also appear to use `index` without a local definition.
