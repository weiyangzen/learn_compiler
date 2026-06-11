# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/crypto/tls.c

Source group: `group-002603-f7936d0db093`
Grouped report: `Docs/researches/groups/group-002603-f7936d0db093_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/crypto/tls.c`
- Purpose: implements kTLS offload control plane over CCM mailbox, including add/delete/reset/update and RX resync handling.
- Important symbols/configuration:
  - Capability masks: `NFP_NET_TLS_CCM_MBOX_OPS_MASK`, opcode masks for RX/TX, combined `NFP_NET_TLS_OPCODE_MASK`.
  - `nfp_net_crypto_set_op()` toggles per-opcode enable bits at `nn->tlv_caps.crypto_enable_off`.
  - Connection counters `ktls_tx_conn_cnt` / `ktls_rx_conn_cnt` drive firmware crypto enable/disable transitions.
  - `nfp_net_tls_ops` exposes `tls_dev_add`, `tls_dev_del`, `tls_dev_resync`.
- Dependencies:
  - Depends on CCM mailbox transport in `ccm_mbox.c`, firmware layouts in `fw.h`, and Linux TLS core APIs.
  - Uses socket family/protocol state from `inet_sk`, `ipv6_pinfo`, TLS driver context helpers, socket lookup helpers for RX resync.
- Integration role:
  - Adds/removes TLS records in firmware, keeps driver-side `fw_handle` and TX `next_seq`, and wires NFP netdev into kernel TLS offload feature bits.
  - RX resync requests coming from firmware are translated back to socket-level `tls_offload_rx_resync_request()`.
- Risks:
  - Key material handling is security-sensitive; code relies on mailbox layer not reallocating the sent `skb` so `memzero_explicit(back, ...)` scrubs secrets afterward.
  - TX path uses synthetic connection ID in place of TX L3 addresses; that is intentional but easy to misread.
  - RX socket lookup validates offsets against `pkt_len` but otherwise depends on packet structure and handle matching.
  - Posted RX resync mailbox updates are asynchronous and errors are only counted/logged, not synchronously surfaced.
- Study notes:
  - `nfp_net_tls_add()` is the main control-flow hub: capability gate, connection count change, message formatting, secure cleanup, FW reply handling, TLS ctx installation.
  - `nfp_net_tls_init()` shows the full enablement sequence: firmware reset, clear crypto enable bits, set `NETIF_F_HW_TLS_{RX,TX}`, then publish `tlsdev_ops`.
