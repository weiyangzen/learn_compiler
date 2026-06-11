# Research: sources/bpf-next/include/uapi/linux/tls.h

Source group: `group-003882-36b6e683c50c`
Grouped report: `Docs/researches/groups/group-003882-36b6e683c50c_research.md`

## `sources/bpf-next/include/uapi/linux/tls.h`
UAPI for kernel TLS socket options and crypto parameter blobs. Important symbols are socket option IDs (`TLS_TX`, `TLS_RX`, etc.), version helpers/macros, cipher IDs plus per-cipher size constants, `struct tls_crypto_info`, cipher-specific TLS 1.2 crypto-info structs, and `TLS_INFO_*`/`TLS_CONF_*` enums for querying configuration. It depends on `<linux/types.h>` and is consumed by userspace configuring kTLS offload/software modes via `setsockopt`/`getsockopt`. Risks: ABI consumers must match version/cipher struct layout exactly, especially IV/key/salt/record-sequence sizes and zero-length fields like ChaCha20-Poly1305 salt.
