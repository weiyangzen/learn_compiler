# Chunk Research: chunk_4c15e594d174_0001

Source path: `sources/linux/drivers/net/wireless/ath/ath12k/debugfs_htt_stats.c`
Line range: 1-5977

## Scope

This chunk contains the file header, includes, shared formatting helpers, nearly all HTT extended-stat TLV printer implementations, and the first part of the HTT stats tag dispatcher `ath12k_dbg_htt_ext_stats_parse()`. It is debugfs-oriented formatting code: firmware-provided HTT stats TLVs are cast to concrete little-endian structures, decoded, and appended into `struct debug_htt_stats_req->buf` for later debugfs exposure. The chunk ends mid-switch in `ath12k_dbg_htt_ext_stats_parse()` after the `HTT_STATS_LATENCY_CNT_TAG` case; the rest of the dispatcher and debugfs file operations are outside this line range.

## APIs And Entry Points

- Local buffer helpers:
  - `print_array_to_buf_index()` appends indexed `__le32` arrays as `index:value` pairs with optional header/footer and a caller-provided starting index.
  - `print_array_to_buf()` is the zero-based wrapper.
  - `print_array_to_buf_s8()` formats signed 8-bit arrays with explicit starting index.
- RU and puncturing string helpers:
  - `ath12k_htt_ax_tx_rx_ru_size_to_str()` and `ath12k_htt_be_tx_rx_ru_size_to_str()` map AX/BE RU-size enums to text.
  - `ath12k_tx_ru_size_to_str()` selects AX or BE decoding from `enum ath12k_htt_stats_ru_type`.
  - `ath12k_htt_get_punct_dir_type_str()`, `ath12k_htt_get_punct_ppdu_type_str()`, and `ath12k_htt_get_punct_pream_type_str()` map puncturing enum fields to display strings.
- TLV printer family: every `ath12k_htt_print_*_tlv()` or `htt_print_*_tlv()` in this chunk accepts `(const void *tag_buf, u16 tag_len, struct debug_htt_stats_req *stats_req)`, validates enough TLV length for fixed structures in many cases, decodes the structure, appends text with `scnprintf()`, and updates `stats_req->buf_len`.
- Dispatcher:
  - `ath12k_dbg_htt_ext_stats_parse(struct ath12k_base *ab, u16 tag, u16 len, const void *tag_buf, void *user_data)` begins at line 5794. It casts `user_data` to `struct debug_htt_stats_req *` and dispatches `HTT_STATS_*_TAG` values to matching printers. The `ab` parameter is unused in the visible section.

## TLV Coverage In This Chunk

The visible printers cover these major HTT stats domains:

- TX PDEV common, underrun, flush, SIFS, SIFS histogram, control-path TX, MU PPDU distribution, and channel switch timing.
- Scheduler and TXQ stats: TX scheduler common, per-TXQ scheduler, posted/reaped commands, SU scheduling order, ineligibility, and supercycle triggers.
- Hardware and reset health: PDEV error counters, interrupt misc counters, WHAL TX counters, hardware WAR arrays, DMAC reset stats, PHY stats/counters/reset/TPC stats, and channel-switch history.
- TQM and TX datapath: TQM common/error/gen/list/pdev stats, TX DE common/EAPOL/classify/classify-failed/status/enqueue/discard/completion stats.
- TX self-generated frames: common, AC/AX/BE counts, AC/AX/BE error counts, and AC/AX/BE scheduler-status/flag-error arrays.
- Shared firmware structures: HTT string TLV, SRING stats, SFM common/client/user stats.
- MU/OFDMA and beamforming: MU-MIMO scheduler/group/MPDU stats, CCA counters/histories, sounding stats, OBSS PD stats, TXBF per-rate stats, OFDMA AX NDPA/NDP/BRP/steer/steer-MPDU stats, BE OFDMA rate stats, scheduler OFDMA stats, and MBSSID control-frame stats.
- RX-facing stats: RX PDEV FW stats, UL OFDMA trigger/user stats, UL MU-MIMO trigger stats, RX FSE stats, RX PDEV rate and rate-extension stats.
- Newer/MLO/RTT feature areas: PDEV TDMA, MLO scheduler, MLO IPC, RTT responder/init/hardware/TBR queued/TBR command-result stats.
- Misc rate and table stats: PER-by-rate, AST entries, puncture stats, TX PDEV rate stats, and histogram stats.

## Control Flow

Most functions follow a common straight-line pattern:

1. Cast `tag_buf` to the expected `struct ath12k_htt_*_tlv` type.
2. Load `buf`, `len`, and `buf_len = ATH12K_HTT_STATS_BUF_SIZE` from `stats_req`.
3. For fixed-size TLVs, return early if `tag_len < sizeof(*typed_tlv)`.
4. Convert little-endian words using `le32_to_cpu()`, `__le32_to_cpu()`, `le32_get_bits()`, `u32_get_bits()`, or `ath12k_le32hilo_to_u64()`.
5. Append one or more human-readable lines to the stats output buffer.
6. Store the new length back to `stats_req->buf_len`.

Variable-length array TLVs often derive an element count from `tag_len >> 2`, sometimes clamped with `min_t()` to a known maximum. Examples include underrun/flush/SIFS arrays, scheduler command arrays, TQM histogram arrays, SFM user arrays, HW WAR arrays, and several rate/histogram arrays.

Several printers contain mode-dependent branching:

- `htt_print_tx_pdev_mu_ppdu_dist_stats_tlv()` selects AC/AX/BE headings and prefixes from `hw_mode`.
- `ath12k_htt_print_tx_pdev_mu_mimo_mpdu_stats_tlv()` switches by `tx_sched_mode` and then bounds `user_index` against AC, AX, or OFDMA user limits before printing user-scoped counters.
- `ath12k_htt_print_tx_sounding_stats_tlv()` branches across AC, AX, BE, and common sounding modes and prints mode-specific bandwidth/user layouts, including BE 320 MHz fields.
- `ath12k_htt_print_tx_per_rate_stats_tlv()` branches by RC mode to choose DL/UL SU, MU-MIMO, or OFDMA headings and label semantics. RU-size output is only emitted for OFDMA modes when `ru_type` is not invalid, with AX or BE RU-size count selected by `ru_type`.
- `ath12k_htt_print_puncture_stats_tlv()` decodes direction, PPDU type, and preamble type through helper string functions and iterates puncturing-pattern counters.
- `ath12k_htt_print_chan_switch_stats_tlv()` clamps firmware `switch_count`, skips empty history, and prints channel-switch records in reverse chronological order.

The dispatcher starts a large `switch (tag)`. Within this chunk it maps early and mid-range `HTT_STATS_*_TAG` enum values to the corresponding local printers through `case` labels and `break`s. The first visible portion covers TX PDEV, scheduler, HW, TQM, TX DE, TX selfgen, string/SRING/SFM, RX firmware, MU-MIMO, CCA, sounding, OBSS PD, and begins latency cases. The switch is incomplete in this chunk.

## State And Data Ownership

- The only mutable shared object threaded through the visible printers is `struct debug_htt_stats_req`, specifically:
  - `stats_req->buf`: caller-owned output buffer.
  - `stats_req->buf_len`: append offset updated by each printer.
- This chunk does not allocate or free the output buffer; allocation/lifetime is outside the visible line range.
- It reads firmware-provided TLV memory via `tag_buf` and does not retain pointers after return.
- No locking appears in this chunk. Synchronization, if needed, is expected at the caller/debugfs request layer outside or after this chunk.
- All printer functions are `static`, so their intended API surface is internal to this translation unit. The parser is also `static` and is likely registered as a callback by later code in the same file.
- Local stack buffers appear in format-heavy functions:
  - `char str_buf[ATH12K_HTT_MAX_STRING_LEN]` in MU PPDU distribution and DLPAGER formatting.
  - `char data[ATH12K_HTT_MAX_STRING_LEN]` in the string TLV printer.

## Dependencies

- Kernel facilities: `linux/vmalloc.h`, `scnprintf()`, `snprintf()`, `memset()`, integer types, endian helpers, bitfield helpers, and `min_t()`.
- ath12k local headers:
  - `core.h` provides core `struct ath12k_base`, `struct ath12k`, and embeds the debug stats request pointer in driver state.
  - `debug.h` supplies ath12k debug infrastructure.
  - `debugfs_htt_stats.h` provides `ATH12K_HTT_STATS_BUF_SIZE`, `struct debug_htt_stats_req`, HTT tag enums, TLV struct definitions, and the many counter-size/bitmask constants used by the printers.
  - `dp_tx.h` and `dp_rx.h` provide datapath-related type/constant context used by HTT stats structures.
- Firmware ABI dependency is strong: every cast from `tag_buf` assumes the HTT stats TLV layout in `debugfs_htt_stats.h` matches the firmware payload for the received `HTT_STATS_*_TAG`.

## Risks And Edge Cases

- Buffer accounting is mostly bounded by `scnprintf()`, but functions repeatedly pass `buf + len` and `buf_len - len` without a global guard that `len <= buf_len`. If `stats_req->buf_len` ever reaches or exceeds `ATH12K_HTT_STATS_BUF_SIZE`, unsigned subtraction can underflow and pointer arithmetic can move beyond the buffer.
- Some variable-length array printers trust firmware-provided element counts more than the fixed struct layout:
  - `ath12k_htt_print_txbf_ofdma_ax_ndpa_stats_tlv()`, `_ndp_stats_tlv()`, `_brp_stats_tlv()`, and `_steer_stats_tlv()` read `num_elems_*` from the TLV and iterate without visibly clamping it to the actual trailing array capacity or to `tag_len`.
  - `ath12k_htt_print_pdev_rtt_tbr_cmd_res_stats_tlv()` iterates `tbr_num_sch_cmd_result_buckets` from the TLV without a visible upper bound in this chunk.
  - Some simple array printers use `tag_len >> 2` directly without subtracting fixed headers; this is safe only if the corresponding TLV struct is pure array or the ABI intentionally reports array-only length.
- `print_array_to_buf_s8()` unconditionally decrements `index` after the loop. If called with `array_len == 0`, `index` becomes negative before the bounds check. No calls are visible in this chunk, but future use should guard zero-length arrays.
- Several functions manually remove trailing commas by `len--` or `str_buf[str_buf_len - 1] = '\0'`. These are correct only when at least one element was appended. Where element counts can be zero from firmware, this can erase prior output or write before the intended string segment.
- `htt_print_pdev_ctrl_path_tx_stats_tlv()` appears to test `if (len < sizeof(*htt_stats_buf)) return;` instead of `if (tag_len < sizeof(*htt_stats_buf)) return;`. Since `len` is the current output-buffer offset, this check does not validate input TLV size and may incorrectly skip or allow parsing depending on prior output length.
- `ath12k_htt_print_hw_stats_intr_misc_tlv()` prints `hw_intr_name` as `%s` from firmware-provided TLV memory. This assumes the field is NUL-terminated within the received struct.
- Integer loop variables are often `u8`, while element counts may be `u16` or `u32`. If a firmware count exceeds 255 and is not clamped to a smaller constant, `u8` loop wraparound can cause incorrect iteration or hangs. Many constants are probably small, but the safety relies on header definitions and ABI constraints.
- This code is diagnostic, but malformed firmware events can still affect kernel memory safety because the parser runs in the driver and reads raw TLV payloads.

## Unresolved Cross-Chunk References

- `ath12k_dbg_htt_ext_stats_parse()` is cut off at line 5977. The continuation starting at line 5978 completes the remaining `case` labels, default handling, and `return 0`.
- The actual HTT event handler, request issuance, debugfs file operations, buffer allocation/freeing, completion signaling, and registration functions begin after this chunk and determine how `stats_req->buf`, `stats_req->buf_len`, and parser invocation are synchronized.
- `struct debug_htt_stats_req`, all HTT TLV structures, enum values, and size constants are defined in `debugfs_htt_stats.h`; this chunk depends on them but does not define them.
- `ath12k_le32hilo_to_u64()` and signed endian helper `a_sle32_to_cpu()` are used but defined elsewhere.
- Because this chunk is nearly the full file but not the end, any whole-file assessment must merge this with the tail chunk that contains `ath12k_debugfs_htt_ext_stats_handler()`, debugfs read/write/open/release handlers, reset handling, and debugfs registration.
