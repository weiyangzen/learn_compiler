# Research: sources/bpf-next/drivers/net/ethernet/intel/idpf/idpf_lan_txrx.h

Source group: `group-002510-8e70944d26b0`
Grouped report: `Docs/researches/groups/group-002510-8e70944d26b0_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/idpf/idpf_lan_txrx.h`
- Purpose: shared TX/RX hardware format definitions: RSS hash IDs/default masks, TX descriptor bitfields, completion formats, and flex/context descriptor layouts.
- Important symbols: `enum idpf_rss_hash`, `IDPF_DEFAULT_RSS_HASH(_EXPANDED)`, TX completion masks like `IDPF_TXD_COMPLQ_*`, base/flex/context descriptor structs (`idpf_base_tx_desc`, `idpf_base_tx_ctx_desc`, `idpf_flex_tx_desc`, `idpf_flex_tx_sched_desc`, `idpf_flex_tx_ctx_desc`), and descriptor command enums.
- Dependencies/integration: used by data-path code such as single-queue TX, RSS programming, and any split/flex descriptor producers/consumers; relies on Linux bit helpers and little-endian field access.
- Risks/study notes: this header is wire-format sensitive; callers must use the exact DTYPE/command/mask combinations and endian conversions. The RSS constants expose which hash classes the driver intends to advertise by default.
