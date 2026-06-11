# Research: sources/bpf-next/drivers/net/wireless/intel/iwlegacy/4965-debug.c

Source group: `group-002797-bf595a4fa94f`
Grouped report: `Docs/researches/groups/group-002797-bf595a4fa94f_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlegacy/4965-debug.c`

**Purpose.** Debugfs-facing statistics dumper for the 4965 iwlegacy driver. It formats the firmware/uCode statistics snapshots already stored in `il->_4965.{stats,accum_stats,delta_stats,max_delta}` into text for userspace reads.

**Important symbols/configuration.**
- `fmt_value`, `fmt_table`, `fmt_header`: fixed layout strings for one-value vs current/cumulative/delta/max tables.
- `il4965_stats_flag()`: decodes `il->_4965.stats.flag`, including clear-state, band (`2.4 GHz` vs `5.2 GHz`), and narrow-band mode.
- `il4965_ucode_rx_stats_read()`: emits RX counters across OFDM, CCK, GENERAL, and OFDM_HT groups.
- `il4965_ucode_tx_stats_read()`: emits TX counters, including aggregate/BA-related retry-scheduler stats.
- `il4965_ucode_general_stats_read()`: emits temperature/timestamp plus general debug/diversity/runtime counters.
- `il4965_debugfs_ops`: wires these readers into the driver’s debugfs ops table.

**Dependencies.**
- Internal driver state from `struct il_priv` and nested `il->_4965` stats layouts defined in `common.h` / `4965.h`.
- Kernel helpers: `scnprintf`, `kzalloc`, `kfree`, `simple_read_from_buffer`, `le32_to_cpu`, `il_is_alive()`.
- Exposed only when the surrounding driver registers `il4965_debugfs_ops` under debugfs-capable builds.

**Integration role.** Read-only observability layer over stats maintained elsewhere in the RX path (`N_STATS`/`C_STATS` handling in the MAC file). It does not collect or update counters; it only snapshots already-computed values for diagnostics.

**Risks.**
- Buffer sizing is heuristic (`sizeof(struct ...)*N + constant`), so future struct growth could silently truncate output; `scnprintf` prevents overflow but not omission.
- Mixed endian handling is intentional but asymmetric: “current” values are `le32_to_cpu(...)`, while cumulative/delta/max are assumed host-endian because they were preprocessed earlier.
- Output can be stale relative to live firmware activity; the file itself documents that it reports the last stats notification, not real-time state.

**Study notes.**
- Useful entry point for understanding what stats the firmware reports and how the driver groups them.
- The four-column pattern maps directly to per-notification (`current`), running sum (`cumulative`), per-interval (`delta`), and peak interval (`max`) maintenance in the main driver.
