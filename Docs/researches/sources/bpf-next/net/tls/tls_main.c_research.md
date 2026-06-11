# Research: sources/bpf-next/net/tls/tls_main.c

Source group: `group-004152-7a8bdef1dee1`
Grouped report: `Docs/researches/groups/group-004152-7a8bdef1dee1_research.md`

## `sources/bpf-next/net/tls/tls_main.c`
- Purpose: top-level kTLS ULP registration and socket integration layer. It defines cipher descriptors, builds per-family/per-config `struct proto` / `proto_ops` variants, owns TLS getsockopt/setsockopt dispatch, and manages `tls_context` lifecycle.
- Important symbols/config: `tls_cipher_desc[]` maps TLS cipher IDs to layout/algorithm metadata; `CHECK_CIPHER_DESC`/`CIPHER_DESC*` enforce ABI/layout assumptions for crypto-info structs. `tls_prots` and `tls_proto_ops` are indexed by IPv4/IPv6 and TX/RX config (`TLS_BASE`, `TLS_SW`, `TLS_HW`, `TLS_HW_RECORD`).
- Dependencies: relies on TCP ULP hooks (`tcp_register_ulp`), socket proto replacement (`sk->sk_prot`, `sk->sk_socket->ops`), software TLS helpers in `tls_sw.c`, device offload helpers, TOE helpers, and per-net proc stats in `tls_proc.c`.
- Integration role: `tls_init()` attaches a `tls_context` only to established TCP sockets, `do_tls_setsockopt_conf()` selects HW or SW offload per direction, and `tls_sk_proto_close()` unwinds per-direction resources before restoring the original TCP proto.
- Risks: heavy concurrency surface around RCU (`icsk_ulp_data`), callback replacement (`sk_write_space`), and partial-record state. Rekey is limited to TLS 1.3 and rejects version/cipher changes. Multiple paths must preserve stats symmetry and resource release ordering.
- Study notes: trace the main state machine through `tls_ctx_create()` -> `do_tls_setsockopt_conf()` -> `update_sk_prot()` -> `tls_sk_proto_close()`. The getsockopt/setsockopt code is the user-visible control-plane contract.
