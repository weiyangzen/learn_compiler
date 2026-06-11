# Research: sources/bpf-next/net/smc/smc_wr.h

Source group: `group-004142-eb7ab1801142`
Grouped report: `Docs/researches/groups/group-004142-eb7ab1801142_research.md`

## `sources/bpf-next/net/smc/smc_wr.h`
- Purpose: WR-layer public types, constants, inline helpers, and function declarations.
- Important symbols/configuration: `SMC_WR_TX_SIZE` (44-byte control payload), `SMC_WR_TX_PEND_PRIV_SIZE` (32-byte opaque completion context), `struct smc_wr_tx_pend_priv`, `struct smc_wr_rx_handler`, and inlines for WR ID generation, link ref hold/put, CQ draining, and RX repost (`smc_wr_rx_post()`).
- Integration/risk/study notes: `smc_wr_rx_post()` increments `wr_rx_id` non-atomically and is documented by usage context rather than enforced locally. These helpers encode assumptions about tasklet/process ownership and link sendability that higher layers must preserve.
