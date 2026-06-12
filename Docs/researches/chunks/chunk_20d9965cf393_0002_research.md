# Chunk Research: chunk_20d9965cf393_0002

Source: `sources/linux/drivers/net/wireless/ath/ath12k/debugfs_htt_stats.c`
Line range: 5978-6441

## Scope

This chunk contains the tail of `ath12k_dbg_htt_ext_stats_parse()`, the HTT extended-stats event handler, the debugfs file operations for selecting, dumping, and resetting HTT stats, and `ath12k_debugfs_htt_stats_register()`.

## APIs and Entry Points

- `ath12k_dbg_htt_ext_stats_parse(struct ath12k_base *ab, u16 tag, u16 len, const void *tag_buf, void *user_data)` is already opened in the previous chunk. Lines 5978-6103 complete its `switch (tag)` and return `0` unconditionally.
- `ath12k_debugfs_htt_ext_stats_handler(struct ath12k_base *ab, struct sk_buff *skb)` handles `HTT_T2H_MSG_TYPE_EXT_STATS_CONF` events from `ath12k_dp_htt_htc_t2h_msg_handler()` in `dp_htt.c`.
- `ath12k_read_htt_stats_type()` and `ath12k_write_htt_stats_type()` implement debugfs `htt_stats_type`.
- `ath12k_debugfs_htt_stats_req(struct ath12k *ar)` sends the host-to-target HTT extended-stats request and waits for completion.
- `ath12k_open_htt_stats()`, `ath12k_release_htt_stats()`, and `ath12k_read_htt_stats()` implement debugfs `htt_stats`.
- `ath12k_write_htt_stats_reset()` implements debugfs `htt_stats_reset`.
- `ath12k_debugfs_htt_stats_register(struct ath12k *ar)` creates the three per-pdev debugfs files:
  - `htt_stats_type`, mode `0600`
  - `htt_stats`, mode `0400`
  - `htt_stats_reset`, mode `0200`

## TLV Dispatch Covered in This Chunk

The parse callback maps these HTT stats tags to formatter helpers:

- Latency profiler: `HTT_STATS_LATENCY_PROF_STATS_TAG`.
- RX UL trigger/user stats: `HTT_STATS_RX_PDEV_UL_TRIG_STATS_TAG`, `HTT_STATS_RX_PDEV_UL_OFDMA_USER_STATS_TAG`, `HTT_STATS_RX_PDEV_UL_MUMIMO_TRIG_STATS_TAG`.
- RX FSE stats: `HTT_STATS_RX_FSE_STATS_TAG`.
- TXBF and OFDMA AX sounding/steering stats: `HTT_STATS_PDEV_TX_RATE_TXBF_STATS_TAG`, `HTT_STATS_TXBF_OFDMA_AX_NDPA_STATS_TAG`, `HTT_STATS_TXBF_OFDMA_AX_NDP_STATS_TAG`, `HTT_STATS_TXBF_OFDMA_AX_BRP_STATS_TAG`, `HTT_STATS_TXBF_OFDMA_AX_STEER_STATS_TAG`, `HTT_STATS_TXBF_OFDMA_AX_STEER_MPDU_STATS_TAG`.
- DLPAGER stats: `HTT_STATS_DLPAGER_STATS_TAG`.
- PHY stats and reset/TPC counters: `HTT_STATS_PHY_STATS_TAG`, `HTT_STATS_PHY_COUNTERS_TAG`, `HTT_STATS_PHY_RESET_STATS_TAG`, `HTT_STATS_PHY_RESET_COUNTERS_TAG`, `HTT_STATS_PHY_TPC_STATS_TAG`.
- SOC/common TXRX stats: `HTT_STATS_SOC_TXRX_STATS_COMMON_TAG`.
- Per-rate and AST stats: `HTT_STATS_PER_RATE_STATS_TAG`, `HTT_STATS_AST_ENTRY_TAG`.
- PDEV puncture, DMAC reset, scheduler algorithm, BE OFDMA rate, MBSSID control-frame, TX/RX rate, histogram, TDMA, MLO scheduler/IPC, RTT responder/initiator/hardware/TBR, TX HWQ common, and channel-switch stats.

Unknown tags fall through `default` and are ignored. The parser does not return an error for unknown or unhandled tags.

## Control Flow

For an HTT extended-stats response:

1. `ath12k_debugfs_htt_ext_stats_handler()` casts `skb->data` to `struct ath12k_htt_extd_stats_msg`.
2. The 64-bit cookie is decoded. The upper 32 bits must match `ATH12K_HTT_STATS_MAGIC_VALUE`; otherwise the event is warned and dropped.
3. The lower 32 bits of the cookie are used as `pdev_id`.
4. Under RCU, `ath12k_mac_get_ar_by_pdev_id()` finds the target `struct ath12k`.
5. The active request pointer is read from `ar->debug.htt_stats.stats_req`; if there is no active request, the event is ignored.
6. Under `ar->data_lock`, the handler extracts the `DONE` bit from `msg->info1` into `stats_req->done` and remembers whether it should complete the waiter.
7. It extracts the stats data length from `msg->info1`, rejects lengths larger than `skb->len`, then calls `ath12k_dp_htt_tlv_iter()` over `msg->data` with `ath12k_dbg_htt_ext_stats_parse()` and `stats_req` as user data.
8. If the response carried `DONE`, the handler completes `stats_req->htt_stats_rcvd`.

For a userspace stats dump:

1. Userspace writes a stats type and optional four config parameters to `htt_stats_type`.
2. Opening `htt_stats` checks the selected type, verifies the hardware state is `ATH12K_HW_STATE_ON`, rejects concurrent requests, allocates `struct debug_htt_stats_req` plus a 512 KiB flexible output buffer, snapshots the type/config, and sends a request.
3. `ath12k_debugfs_htt_stats_req()` initializes completion state, records target pdev id, builds a cookie from the magic value and pdev id, optionally copies nonzero config parameters into `struct htt_ext_stats_cfg_params`, and calls `ath12k_dp_tx_htt_h2t_ext_stats_req()`.
4. The open path waits up to `3 * HZ` for the target to report `DONE`.
5. Reads of `htt_stats` copy `stats_req->buf` to userspace using `simple_read_from_buffer()`.
6. Release frees the request and clears `ar->debug.htt_stats.stats_req`.

For reset:

1. Userspace writes a stats type number to `htt_stats_reset`.
2. The reset path rejects out-of-range types and `ATH12K_DBG_HTT_EXT_STATS_RESET` itself.
3. It sets `cfg0` to `HTT_STAT_DEFAULT_RESET_START_OFFSET`, derives a config word position from `(type >> 5) + 1`, sets one bit in `cfg1`, `cfg2`, or `cfg3`, and sends `ATH12K_DBG_HTT_EXT_STATS_RESET` with cookie `0`.
4. On success it records the reset type in `ar->debug.htt_stats.reset`.

## State and Synchronization

- Persistent debugfs state lives in `ar->debug.htt_stats`:
  - `type` is the selected extended stats type.
  - `cfg_param[4]` are optional request parameters.
  - `reset` stores the last reset stats type.
  - `stats_req` points to the single active dump request.
- Per-open request state lives in `struct debug_htt_stats_req`:
  - `done`, `override_cfg_param`, `pdev_id`, `type`, `cfg_param[4]`, `htt_stats_rcvd`, `buf_len`, and flexible `buf[]`.
- `wiphy_lock()` serializes debugfs type/config changes, request allocation/release, and reset sending.
- `ar->data_lock` protects `stats_req->done` updates against timeout-side inspection.
- RCU protects lookup of `struct ath12k` by pdev id in the asynchronous HTT event handler.
- Only one stats dump can be active per `ar`; a second open of `htt_stats` returns `-EAGAIN`.

## Dependencies

- HTT message and stats definitions from `debugfs_htt_stats.h`, especially `struct ath12k_htt_extd_stats_msg`, `ATH12K_HTT_T2H_EXT_STATS_INFO1_DONE`, `ATH12K_HTT_T2H_EXT_STATS_INFO1_LENGTH`, cookie masks, reset bitmap helpers, and `struct debug_htt_stats_req`.
- Debugfs/VFS helpers: `simple_open`, `simple_read_from_buffer`, `struct file_operations`.
- Kernel user-copy/parsing helpers: `copy_from_user()`, `sscanf()`, `kstrtou32_from_user()`.
- Request transmission: `ath12k_dp_tx_htt_h2t_ext_stats_req()` in `dp_htt.c`, which builds `HTT_H2T_MSG_TYPE_EXT_STATS_CFG`.
- HTT TLV iteration: `ath12k_dp_htt_tlv_iter()`.
- Device lookup and pdev identity: `ath12k_mac_get_ar_by_pdev_id()` and `ath12k_mac_get_target_pdev_id()`.
- Hardware state from `struct ath12k_hw` via `ath12k_ar_to_ah()`.
- Buffer formatting depends on all formatter helpers in earlier chunks, each appending into `stats_req->buf` and updating `stats_req->buf_len`.

## Risks and Edge Cases

- `ath12k_debugfs_htt_ext_stats_handler()` compares the advertised stats payload length against `skb->len`, not the available bytes after the fixed `struct ath12k_htt_extd_stats_msg` header. If `len` is intended to describe only `msg->data`, this check may allow a malformed message whose data length exceeds the remaining skb payload.
- `ath12k_open_htt_stats()` reads `ar->debug.htt_stats.type` before taking `wiphy_lock()`, then uses that pre-lock value later. A concurrent write to `htt_stats_type` could change the stored type between the initial read and the locked snapshot of config parameters.
- In `ath12k_write_htt_stats_reset()`, `cfg_params.cfg1 = 1 << (cfg_params.cfg0 + type)` uses a signed/int `1` and an unmasked shift for the first 32-bit bucket. This is safe only if all types landing in that case imply a shift below 32; the surrounding `param_pos` calculation suggests that intent, but the invariant is external to the line.
- The reset bitmap helper macros use `1 << offset` even for the 64-bit-style helper name. The destination fields are `u32`, so this may be intentional, but the naming can be misleading for reviewers.
- The parser ignores unknown tags silently and still returns success. That is resilient to firmware additions but can hide unsupported/mismatched TLVs in debug output.
- Formatter helpers share a fixed 512 KiB request buffer. Most helpers use `scnprintf()`, and `ath12k_read_htt_stats()` clamps by `ATH12K_HTT_STATS_BUF_SIZE`, but truncation is possible if a large response spans many TLVs.
- `stats_req` lifetime depends on the debugfs open/release path and the target completing before release. The file operations prevent concurrent dump opens, but asynchronous HTT events arriving after timeout or near release depend on `stats_req` being cleared under `wiphy_lock()` while the event handler reads it under RCU without taking that lock.

## Unresolved Cross-Chunk References

- The start of `ath12k_dbg_htt_ext_stats_parse()` and many earlier tag cases are outside this chunk, including the callback signature setup and the first half of the tag dispatch.
- All formatter helpers called by the tag dispatch are defined earlier in this source file and need their own chunk reports for exact field-level parsing, endian conversion, and buffer updates.
- The enum values for all HTT stats tags are defined outside this chunk, mostly in HTT/debugfs headers.
- The exact semantics of `cfg_param[0..3]` are target/stat-type-specific and not resolved in this chunk.
- The exact target response behavior for multi-segment stats, status bits in `info1`, and reset bitmap placement is defined by firmware/HTT protocol comments and request-building code outside this chunk.
