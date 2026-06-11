# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192cu/mac.c

Source group: `group-002866-02f67e2ff8ed`
Grouped report: `Docs/researches/groups/group-002866-02f67e2ff8ed_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192cu/mac.c`
- Purpose: shared 8192C MAC-side helpers reused by CU, including chip-version detection, LLT setup, CAM key programming, interrupt control, EDCA/retry/AMPDU defaults, network mode setup, and RX PHY signal interpretation.
- Important symbols: `rtl92c_read_chip_version()` decodes hardware version and RF topology; `rtl92c_init_llt_table()` programs transmit buffer linkage; `rtl92c_set_key()` maps rtlwifi security state into CAM entries; `rtl92c_init_*` functions write MAC defaults; `_rtl92c_query_rxphystatus()` and `rtl92c_translate_rx_signal_stuff()` compute signal metrics for RX frames.
- Dependencies: shared rtlwifi core/mac/phy/ps/cam/stats helpers, plus CU/CE local headers for regs/defs/trx.
- Integration role: this is the protocol/MAC common layer below CU-specific USB transport; `sw.c` wires many of these functions directly into the CU HAL ops table.
- Risks: mixed CE/CU reuse can obscure transport boundaries; CAM key setup has multiple special cases for AP/mesh/default keys; RX signal code duplicates logic also present in CE `trx.c`, which raises divergence risk.
- Study notes: despite living under `rtl8192cu/`, much of this file is 8192C-common behavior; compare the RX signal functions with `rtl8192ce/trx.c` for variant differences.
