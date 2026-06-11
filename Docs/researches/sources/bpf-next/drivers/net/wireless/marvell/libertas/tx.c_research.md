# Research: sources/bpf-next/drivers/net/wireless/marvell/libertas/tx.c

Source group: `group-002825-5bdde0acdd20`
Grouped report: `Docs/researches/groups/group-002825-5bdde0acdd20_research.md`

## `sources/bpf-next/drivers/net/wireless/marvell/libertas/tx.c`
- Purpose: transmit-side packet preparation for classic Libertas, including `txpd` construction, monitor-mode radiotap interpretation, and TX feedback echoing.
- Key symbols: `lbs_hard_start_xmit()`, `lbs_send_tx_feedback()`, `convert_radiotap_rate_to_mv()`, and `struct txpd` use from `host.h`.
- Dependencies/integration: writes into `priv->tx_pending_buf` for the main thread in `main.c`; mesh-specific TX decoration is delegated to `lbs_mesh_set_txpd()`.
- Risks/study notes: only one pending packet is buffered in core state, so simultaneous mesh/normal TX can return `NETDEV_TX_BUSY`; monitor mode assumes a fixed `tx_radiotap_hdr` at skb head and extracts destination MAC from a fixed 802.11 header offset.
