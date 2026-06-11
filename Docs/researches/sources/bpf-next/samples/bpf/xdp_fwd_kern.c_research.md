# Research: sources/bpf-next/samples/bpf/xdp_fwd_kern.c

Source group: `group-004179-41e9019cf651`
Grouped report: `Docs/researches/groups/group-004179-41e9019cf651_research.md`

## `sources/bpf-next/samples/bpf/xdp_fwd_kern.c`
- Purpose: XDP forwarding sample using `bpf_fib_lookup()` and a devmap to implement L3 forwarding in XDP.
- Key pieces: `xdp_tx_ports` is a `BPF_MAP_TYPE_DEVMAP` of allowed egress ifindexes; `xdp_fwd_flags()` parses Ethernet plus IPv4/IPv6, rejects TTL/hop-limit exhaustion, fills `struct bpf_fib_lookup`, checks lookup result, decrements TTL/hop-limit, rewrites MACs from lookup output, and redirects via `bpf_redirect_map()`; `xdp_fwd` and `xdp_fwd_direct` choose normal vs `BPF_FIB_LOOKUP_DIRECT`.
- Integration/risk/study notes: loaded by `xdp_fwd_user.c`; routing behavior depends on kernel FIB, neighbor state, forwarding sysctls, and driver XDP transmit support; the program intentionally falls back to `XDP_PASS` for many lookup failures so the normal stack can resolve neighbors or handle unsupported paths.
