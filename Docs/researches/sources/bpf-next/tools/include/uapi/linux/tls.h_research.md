# Research: sources/bpf-next/tools/include/uapi/linux/tls.h

Source group: `group-004423-a2a3f4606e29`
Grouped report: `Docs/researches/groups/group-004423-a2a3f4606e29_research.md`

## `sources/bpf-next/tools/include/uapi/linux/tls.h`
- Purpose: kTLS UAPI for configuring TLS offload/record processing on sockets.
- Important symbols: `TLS_TX`, `TLS_RX`, TLS version macros, AES-GCM-128 cipher constants, `TLS_SET_RECORD_TYPE`, `TLS_GET_RECORD_TYPE`, `struct tls_crypto_info`, `struct tls12_crypto_info_aes_gcm_128`.
- Dependencies: `<linux/types.h>`.
- Integration role: userspace sets crypto material on a TCP socket so kernel can handle TLS records in transmit/receive path.
- Risks: ABI is version/cipher-specific; struct contents are raw keying material with exact sizes; only TLS 1.2 AES-GCM-128 is visible in this subset.
- Study notes: minimal header, but semantically security-sensitive because applications pass live session keys.
