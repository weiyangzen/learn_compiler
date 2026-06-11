# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_sock.c

Source group: `group-004601-16061e99738c`
Grouped report: `Docs/researches/groups/group-004601-16061e99738c_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_sock.c`
Purpose: comprehensive verifier coverage for socket-typed pointers from context fields, socket maps/storage, conversion helpers, context-specific readable fields, and packet-pointer invalidation by helpers or tail calls. Important symbols: multiple socket-related maps, `sk_storage_map`, `jmp_table`, many `skb->sk`/`bpf_sk_fullsock`/`bpf_tcp_sock` tests, and C helpers wrapping `bpf_skb_pull_data`, `bpf_xdp_pull_data`, and static/global tail calls. Dependencies/integration: uses `vmlinux.h` BTF types, map types like `SOCKMAP`, `SOCKHASH`, `XSKMAP`, `SK_STORAGE`, and both inline asm and normal C test programs. Risks/study notes: key themes are provenance and lifetime of socket pointers, readable field subsets by program type, and the rule that helper/global-subprog calls which can mutate packet layout invalidate previously checked packet pointers.
