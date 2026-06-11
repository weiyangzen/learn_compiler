# Research: sources/bpf-next/drivers/net/wireless/ath/ath11k/debugfs_htt_stats.c

Source group: `group-002730-a14e37ce4220`
Grouped report: `Docs/researches/groups/group-002730-a14e37ce4220_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/debugfs_htt_stats.c`
Purpose: implements the HTT extended-statistics debugfs path. It lets users select an HTT stats type, sends an HTT host-to-target request, parses the returned TLV stream, formats it into a large text buffer, and exposes that buffer through `debugfs`.

Important symbols/configuration:
- `ath11k_debugfs_htt_ext_stats_handler()` is the receive-side entrypoint. It validates the HTT cookie magic, resolves `pdev_id` to `struct ath11k`, updates `stats_req->done`, parses TLVs with `ath11k_dp_htt_tlv_iter()`, and completes the waiter on final fragments.
- `ath11k_debugfs_htt_stats_req()` builds the cookie, prepares `struct htt_ext_stats_cfg_params`, sends the request via `ath11k_dp_tx_htt_h2t_ext_stats_req()`, and waits up to `3 * HZ`.
- `ath11k_prep_htt_stats_cfg_params()` is the key request-shaping function; it chooses per-type defaults such as “all HWQs”, “all TXQs”, “all command queues”, cumulative CCA mode, or embeds peer MAC bytes into `cfg1..cfg3`.
- Debugfs ABI: `htt_stats_type`, `htt_stats`, and `htt_stats_reset`.
- `ath11k_dbg_htt_ext_stats_parse()` is a large tag-dispatch switch mapping HTT TLV tags to formatter functions.

Dependencies:
- Strong protocol dependency on HTT tag/layout definitions from `debugfs_htt_stats.h` and other ath11k headers.
- Uses datapath helpers (`ath11k_dp_htt_tlv_iter`, `ath11k_dp_tx_htt_h2t_ext_stats_req`), radio lookup (`ath11k_mac_get_ar_by_pdev_id`), and kernel primitives (`completion`, `spin_lock_bh`, `vzalloc/vfree`, `simple_read_from_buffer`).

Integration role:
- This file is the formatting and transport half of the `htt_stats` debugfs feature initialized from `ath11k_debugfs_register()`.
- It enforces a single in-flight HTT stats request per radio through `ar->debug.htt_stats.stats_req`; concurrent opens get `-EAGAIN`.
- It also supports server-side reset of individual HTT stat groups through `htt_stats_reset`.

Risks:
- The parser is large and repetitive; copy/paste mistakes are easy. Two visible examples: `htt_print_peer_ctrl_path_txrx_stats_tlv()` labels both TX and RX sections but prints `peer_rx_mgmt_subtype` in both loops, and `htt_print_tx_sounding_stats_tlv()` appears to print the same four `sounding[]` values for every user iteration.
- Many TLV printers trust that the tag buffer is at least the expected struct size; some variable-length printers clamp with `min_t`, but fixed-layout handlers usually do not validate `len`.
- Output truncation is handled defensively with `scnprintf` and explicit NUL termination, but the code is fundamentally best-effort text formatting into a fixed 512 KiB buffer.
- `ath11k_open_htt_stats()` forbids `PEER_INFO` and `PEER_CTRL_PATH_TXRX_STATS` because no peer-address setup path is visible here; that prevents malformed requests but also means those enum values are not directly usable from this debugfs file alone.

Study notes:
- Read the control flow in this order: `ath11k_debugfs_htt_stats_init()` -> `ath11k_write_htt_stats_type()` -> `ath11k_open_htt_stats()` -> `ath11k_debugfs_htt_stats_req()` -> `ath11k_debugfs_htt_ext_stats_handler()` -> `ath11k_read_htt_stats()`.
- The many `htt_print_*` helpers are mostly mechanical TLV-to-text adapters; the high-value logic is in request preparation, cookie validation, completion handling, and the tag-dispatch table.
- For protocol study, the clearest anchors are the mapping between `enum ath11k_dbg_htt_ext_stats_type`, `ath11k_prep_htt_stats_cfg_params()`, and `ath11k_dbg_htt_ext_stats_parse()`.
