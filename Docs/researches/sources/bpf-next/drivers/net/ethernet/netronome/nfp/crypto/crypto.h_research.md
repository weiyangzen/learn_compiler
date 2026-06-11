# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/crypto/crypto.h

Source group: `group-002603-f7936d0db093`
Grouped report: `Docs/researches/groups/group-002603-f7936d0db093_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/crypto/crypto.h`
- Purpose: small public header for NFP crypto offload state and feature-gated TLS/IPsec interfaces.
- Important symbols/configuration:
  - `struct nfp_net_tls_offload_ctx` stores FW handle and TX-only `next_seq`; `rx_end[0]` marks split between RX/TX state budgets.
  - `struct nfp_ipsec_offload` carries outbound sequence numbers plus SA handle.
  - `CONFIG_TLS_DEVICE` and `CONFIG_NFP_NET_IPSEC` gate real implementations vs stubbed no-op / `-EOPNOTSUPP`.
- Dependencies:
  - Forward declarations for `net_device`, `nfp_net`, `nfp_net_tls_resync_req`, plus types from networking/TLS/IPsec code included elsewhere.
- Integration role:
  - Shared contract between `tls.c`, `ipsec.c`, and the main netdev code.
  - Ensures callers can compile cleanly without feature support.
- Risks:
  - `nfp_net_tls_offload_ctx` layout is ABI-sensitive against TLS driver state size assertions in `tls.c`.
  - Stubs hide unsupported features at compile time; runtime callers must still handle `-EOPNOTSUPP`.
- Study notes:
  - This file is mostly interface surface; behavior lives in `tls.c` and `ipsec.c`.
