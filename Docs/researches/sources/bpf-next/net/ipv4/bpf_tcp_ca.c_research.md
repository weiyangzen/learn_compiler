# Research: sources/bpf-next/net/ipv4/bpf_tcp_ca.c

Source group: `group-004062-093acc01d559`
Grouped report: `Docs/researches/groups/group-004062-093acc01d559_research.md`

## `sources/bpf-next/net/ipv4/bpf_tcp_ca.c`
- Purpose: enables BPF `struct_ops` implementations of `tcp_congestion_ops`, including verifier policy, kfunc exposure, registration/update hooks, and stub CFI-compatible ops.
- Important symbols: `bpf_tcp_ca_init()` resolves BTF IDs for `sock`, `tcp_sock`, and `tcp_congestion_ops`; `bpf_tcp_ca_is_valid_access()` and `bpf_tcp_ca_btf_struct_access()` restrict allowed context/member access; `bpf_tcp_ca_get_func_proto()` whitelists helper functions depending on the attached congestion-op method; `bpf_tcp_congestion_ops` is the registered `bpf_struct_ops`.
- Exposed helpers/kfuncs: custom helper `bpf_tcp_send_ack`; sock storage get/delete; restricted `setsockopt`/`getsockopt`; coarse ktime; kfunc set includes `tcp_reno_ssthresh`, `tcp_reno_cong_avoid`, `tcp_reno_undo_cwnd`, `tcp_slow_start`, `tcp_cong_avoid_ai`.
- Registration flow: `bpf_tcp_ca_reg()`/`unreg()`/`update()` call into TCP congestion-control registration APIs; `bpf_tcp_ca_validate()` delegates to `tcp_validate_congestion_control()`.
- Stub ops: `__bpf_ops_tcp_congestion_ops` provides no-op/default C stubs for every supported callback so CFI and indirect call expectations are satisfied.
- Dependencies: BPF verifier/BTF infrastructure, TCP congestion-control core, socket local storage, and late init registration via `late_initcall`.
- Risks: writable access is intentionally narrow and method-sensitive; helper availability differs for `release()` to avoid resource allocation during teardown; BTF field offsets are used directly, so struct layout drift matters.
- Study notes: this file is mostly policy, not algorithm logic. Read it as “what a BPF TCP CC program is allowed to see and do,” then map those permissions to `struct tcp_congestion_ops`.
