## `sources/bpf-next/drivers/net/wireless/ath/ath12k/debugfs_htt_stats.c`

Partial file implementing ath12k debugfs HTT extended statistics formatting. The visible code is almost entirely TLV-to-text printers: each handler casts a firmware HTT stats TLV payload to a specific `struct ath12k_htt_*`, validates `tag_len` against `sizeof(*struct)` for fixed records, endian-converts `__le32` fields, appends human-readable lines to `struct debug_htt_stats_req::{buf,buf_len}`, and stores the updated length.

Important shared helpers include `print_array_to_buf_index()`, `print_array_to_buf()`, and `print_array_to_buf_s8()` for indexed array output, plus RU/preamble/direction/string mappers such as `ath12k_htt_ax_tx_rx_ru_size_to_str()`, `ath12k_htt_be_tx_rx_ru_size_to_str()`, `ath12k_tx_ru_size_to_str()`, and puncturing helpers. Most printers are named after HTT tags, for example TX pdev common/flush/SIFS stats, scheduler/TQM/DE/selfgen stats, HW error/WAR stats, RX firmware/rate stats, sounding/TXBF/OFDMA stats, PHY/reset/TPC stats, RTT responder/initiator stats, MLO stats, channel switch stats, and puncture stats.

Dependencies are kernel and ath12k-local: `<linux/vmalloc.h>`, `core.h`, `debug.h`, `debugfs_htt_stats.h`, `dp_tx.h`, and `dp_rx.h`. The code relies heavily on kernel helpers/macros such as `scnprintf()`, `min_t()`, `min()`, `le32_to_cpu()`, `__le32_to_cpu()`, `le32_get_bits()`, `u32_get_bits()`, and many `ATH12K_HTT_*` constants and packed TLV structs defined outside this chunk.

Integration role is visible in `ath12k_dbg_htt_ext_stats_parse()`, a tag-dispatch callback taking `struct ath12k_base *ab`, HTT `tag`, `len`, `tag_buf`, and `user_data`. It casts `user_data` to `debug_htt_stats_req` and switches on `HTT_STATS_*_TAG` constants, calling the matching formatter. The parser is the bridge between binary firmware TLV stats and debugfs-readable text.

Risks and notable issues visible in this chunk:
- Buffer length accounting is repetitive and mostly trusts `stats_req->buf_len`; if it ever exceeds `ATH12K_HTT_STATS_BUF_SIZE`, unsigned `buf_len - len` style arithmetic can become unsafe.
- Several `len--`, `index--`, or `str_buf[--index]` paths assume at least one element was printed. Zero-element TLVs can underflow in places such as `print_array_to_buf_s8()` and OFDMA/TXBF array printers.
- `htt_print_pdev_ctrl_path_tx_stats_tlv()` checks `if (len < sizeof(*htt_stats_buf))` using current output length instead of `tag_len`, which appears wrong from the surrounding pattern.
- Some firmware-provided element counts are used without clamping to the remaining `tag_len` or visible array capacity, e.g. `num_elems_ax_*` and TBR scheduler result buckets.
- A few fields look suspicious from local evidence: `producer_full` extracts from `head_tail_ptr` despite `sring_stat` holding `consumer_empty__producer_full`; `rate_based_dlofdma_probing_count` prints `rate_based_dlofdma_disabled_cnt`; BE selfgen sched status prints `be_basic_trig_sch_flag_err` twice with different lengths.
- Most strings from TLVs are printed with `%s`; correctness depends on firmware-provided NUL termination in the struct definitions, not shown here.

Study notes: read this file alongside `debugfs_htt_stats.h`, because the ABI contract is encoded in the TLV struct layouts, tag IDs, bit masks, and array bounds. The main mental model is “binary little-endian HTT stats TLV in, append debugfs text out.” When modifying or auditing, verify three things for each handler: `tag_len` covers every accessed field, variable arrays are clamped to both payload length and declared maximum, and every firmware endian field is converted before printing.
