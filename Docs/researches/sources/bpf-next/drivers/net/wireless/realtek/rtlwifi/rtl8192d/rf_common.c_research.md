# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192d/rf_common.c

Source group: `group-002867-134cb7c3da8b`
Grouped report: `Docs/researches/groups/group-002867-134cb7c3da8b_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192d/rf_common.c`
Purpose: shared RF6052-specific bandwidth and transmit-power programming.

Important symbols/configuration: `rtl92d_phy_rf6052_set_bandwidth()`, `rtl92d_phy_rf6052_set_cck_txpower()`, and `rtl92d_phy_rf6052_set_ofdm_txpower()`. OFDM power programming is built from `_rtl92d_phy_get_power_base()`, regulatory-mode selection in `_rtl92d_get_txpower_writeval_by_regulatory()`, and register writes via `_rtl92d_write_ofdm_power_reg()`.

Dependencies/integration: consumes efuse TX power tables populated by `hw_common.c`, per-rate offsets captured in `rtlphy->mcs_offset`, and low-level BB/RF accessors from `phy_common.c`.

Risks/study notes: regulatory mode `0..3` substantially changes power derivation logic. The code clamps per-byte TX power late, after aggregating base plus offset, which is easy to miss when tracing effective power.
