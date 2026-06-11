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
