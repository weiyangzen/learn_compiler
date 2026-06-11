# Research: sources/bpf-next/drivers/net/wireless/ath/ath12k/debugfs_htt_stats.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/net/wireless/ath/ath12k/debugfs_htt_stats.c`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/net/wireless/ath/ath12k/debugfs_htt_stats.c/chunk-fcb19a32187e-00001-of-00002_research.md` |
| 2 | 262144-275863 | `Docs/researches/chunks/sources/bpf-next/drivers/net/wireless/ath/ath12k/debugfs_htt_stats.c/chunk-fcb19a32187e-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-fcb19a32187e-00001-of-00002`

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

### Chunk 2: `chunk-fcb19a32187e-00002-of-00002`

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/debugfs_htt_stats.c`

**Purpose:** This chunk implements the receive-side handler and debugfs file operations for ath12k HTT extended statistics. It parses firmware HTT stats TLVs, exposes a stats type selector, triggers stats collection on debugfs open, returns the accumulated formatted buffer on read, and provides a reset control.

**Important symbols/configuration:**
- `ath12k_debugfs_htt_ext_stats_handler()` validates the HTT stats cookie, maps `pdev_id` to `struct ath12k`, updates request completion state, bounds-checks message length, and dispatches TLV parsing through `ath12k_dp_htt_tlv_iter()`.
- `ath12k_dbg_htt_ext_stats_parse()` is the TLV tag dispatcher in the visible switch tail; each `HTT_STATS_*_TAG` maps to a specific `ath12k_htt_print_*_tlv()` formatter.
- `ath12k_read_htt_stats_type()` / `ath12k_write_htt_stats_type()` expose and configure `ar->debug.htt_stats.type` plus up to four cfg parameters.
- `ath12k_debugfs_htt_stats_req()` constructs a magic/pdev cookie, optionally applies cfg params, sends `ath12k_dp_tx_htt_h2t_ext_stats_req()`, and waits up to `3 * HZ`.
- `ath12k_open_htt_stats()` allocates one active `debug_htt_stats_req`, sends the request, then stores it in `file->private_data`.
- `ath12k_write_htt_stats_reset()` sends a reset request using bitmap placement derived from the stats type.
- Registered debugfs files:
  - `htt_stats_type` mode `0600`
  - `htt_stats` mode `0400`
  - `htt_stats_reset` mode `0200`

**Dependencies:** This code depends on ath12k core/mac/debug structures, HTT/DP request helpers, TLV iteration, Linux debugfs/file operations, completions, RCU, spinlocks, `wiphy_lock()`, endian helpers, bitfield helpers, and userspace copy/read helpers.

**Integration role:** The chunk bridges userspace debugfs controls to firmware HTT extended stats. Users select a stats type, open/read `htt_stats`, and the driver sends a firmware request, receives asynchronous HTT responses, formats TLVs into `stats_req->buf`, and completes once firmware marks the stream done.

**Risks and edge cases:**
- Only one outstanding stats request per `ar` is allowed; concurrent opens return `-EAGAIN`.
- `len > skb->len` is rejected, but the visible code assumes `skb->data` contains at least the fixed HTT stats message header before reading it.
- Timeout handling marks `stats_req->done = true`; late firmware events may still arrive and interact with the request pointer if release timing overlaps.
- `ath12k_write_htt_stats_type()` treats all-zero cfg params as “no override” later, so callers cannot intentionally override with four zero values.
- Reset bitmap calculation is sensitive to stats type ranges and constants such as `HTT_STAT_DEFAULT_RESET_START_OFFSET`.

**Study notes:** Focus on the lifecycle of `debug_htt_stats_req`: allocated during `htt_stats` open, linked through `ar->debug.htt_stats.stats_req`, filled by async TLV callbacks, read through `simple_read_from_buffer()`, then freed on release. The locking split matters: debugfs configuration uses `wiphy_lock()`, completion state uses `data_lock`, and pdev lookup is protected by RCU.
