# Research: sources/bpf-next/net/tls/tls.h

Source group: `group-004151-a8cc52c5ae6e`
Grouped report: `Docs/researches/groups/group-004151-a8cc52c5ae6e_research.md`

## `sources/bpf-next/net/tls/tls.h`
Primary internal TLS header: it defines cipher descriptors, record layout helpers, inline sequence/IV/AAD manipulation, TLS statistics macros, and the internal API surface spanning procfs, software TLS, device offload, strparser, and record pushing. Important symbols are `struct tls_cipher_desc`, `struct tls_rec`, the `tls_cipher_desc[]` table contract, and helpers like `tls_advance_record_sn()`, `tls_fill_prepend()`, and `tls_make_aad()` that encode protocol-critical wire formatting.

Dependencies are external kernel TLS UAPI/protocol headers plus many implementation units in `net/tls/`. Main risks/study areas are cryptographic-format correctness and version/cipher branching: sequence arithmetic, TLS 1.2 vs 1.3 header/nonce handling, CHACHA20 special cases, and the many `#ifdef CONFIG_TLS_DEVICE` stubs that alter behavior depending on build configuration.
