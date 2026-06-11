# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/rpm.c

Source group: `group-002536-3af5a3582ba9`
Grouped report: `Docs/researches/groups/group-002536-3af5a3582ba9_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/rpm.c`
- Purpose: MAC/RPM implementation for CN10K-class parts, supplying a `struct mac_ops` backend used by CGX/RVU code for link, pause/PFC, PTP, stats, FEC, loopback, reset, and X2P control.
- Important symbols/configuration: two ops tables (`rpm_mac_ops`, `rpm2_mac_ops`) select between original RPM and CN10KB/RPM2 layouts; `is_dev_rpm2()` switches register model and feature limits like `dmac_filter_count`. Thin MMIO wrappers `rpm_read()`/`rpm_write()` funnel through `cgx_read/cgx_write`.
- Core behavior: enable/disable TX/RX (`rpm_lmac_tx_enable`, `rpm_lmac_rx_tx_enable`, `rpm_enadis_rx`), configure pause/PFC (`rpm_lmac_enadis_pause_frm`, `rpm_lmac_pfc_config`, `rpm_cfg_pfc_quanta_thresh`), expose stats/FEC counters with lock-serialized latched-register reads, and configure one-step PTP fields in `rpm_lmac_ptp_config()`. FIFO split logic is hardware-topology aware in `rpm_get_lmac_fifo_len()` and `rpm2_get_lmac_fifo_len()`.
- Dependencies/integration: depends on CGX framework types/functions (`cgx.h`, `lmac_common.h`), `rpm.h` register definitions, and the generic `mac_ops` contract consumed from `rvu_cgx.c`.
- Risks: heavy reliance on shared-latch counter semantics means missing locks would corrupt stats; this file correctly uses `rpm->lock` for those paths. Many behaviors branch on hardware generation and USX mode (`is_mac_rpmusx()`), so register misuse across revisions is a primary regression risk. Several functions return previous enable state vs success code (`rpm_lmac_tx_enable()`), which callers must understand.
- Study notes: treat this file as the concrete MAC backend for CN10K when reading `rvu_cgx.c`; almost every AF mailbox MAC request ends here through `mac_ops`.
