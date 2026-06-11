# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/xdp_synproxy_kern.c

Source group: `group-004603-0a7561217914`
Grouped report: `Docs/researches/groups/group-004603-0a7561217914_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/xdp_synproxy_kern.c`
- **Purpose:** Full XDP/TC SYN-cookie responder for TCP SYN flood mitigation. It parses Ethernet/IPv4/IPv6/TCP, checks conntrack state, validates checksums, synthesizes SYN-ACKs, and validates final ACK cookies.
- **Key symbols/config:** `values` array map packs MSS/wscale/TTL plus SYNACK counter; `allowed_ports` gates protected destination ports; `syncookie_xdp()` and `syncookie_tc()` share `syncookie_part1/part2`; local `bpf_ct_opts___local` and `__ksym` conntrack helpers bridge missing `vmlinux.h` symbols when `NF_CONNTRACK` is modular.
- **Dependencies/integration/risk notes:** Depends on XDP/TC helpers (`bpf_xdp_adjust_tail`, `bpf_skb_change_tail`, raw syncookie helpers, conntrack lookup/release). Verifier-aware code is central: bounded parsing via `next()`, `bpf_loop()`, `volatile tsopt`, packet revalidation after tail changes. Explicitly unsupported paths are important study points: VLANs, IPv6 extension headers, fragmented IPv4 TCP, and only configured ports are handled.
