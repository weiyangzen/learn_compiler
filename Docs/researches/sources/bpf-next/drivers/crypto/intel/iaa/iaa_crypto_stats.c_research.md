# Research: sources/bpf-next/drivers/crypto/intel/iaa/iaa_crypto_stats.c

Source group: `group-001239-cb1d732f5ce4`
Grouped report: `Docs/researches/groups/group-001239-cb1d732f5ce4_research.md`

## `sources/bpf-next/drivers/crypto/intel/iaa/iaa_crypto_stats.c`
Purpose: debugfs-backed statistics collection for the Intel IAA crypto driver. It tracks global totals plus per-device and per-workqueue compression/decompression usage and a few completion error classes.

Important symbols/configuration:
- Global `atomic64_t` counters: `total_comp_calls`, `total_decomp_calls`, `total_sw_decomp_calls`, byte totals, and completion error counters.
- Update helpers such as `update_total_comp_calls()`, `update_wq_comp_bytes()`, `update_completion_timeout_errs()`.
- Reset/show helpers: `reset_iaa_crypto_stats()`, `reset_device_stats()`, `global_stats_show()`, `wq_stats_show()`.
- Debugfs entrypoints: `iaa_crypto_debugfs_init()`, `iaa_crypto_debugfs_cleanup()`, `wq_stats_reset_fops`.

Dependencies:
- Linux debugfs/seq_file infrastructure.
- IAA driver globals/types from `"iaa_crypto.h"` and `"iaa_crypto_stats.h"`, especially `iaa_devices`, `iaa_devices_lock`, `struct iaa_device`, `struct iaa_wq`.
- IDXD workqueue private-data access via `idxd_wq_get_private()`.

Integration role:
- This is instrumentation only; other IAA code calls the exported update helpers on request submission/completion paths.
- Debugfs exposes:
  - `iaa_crypto/global_stats`
  - `iaa_crypto/wq_stats`
  - `iaa_crypto/stats_reset`

Risks:
- File creation return values are ignored; partial debugfs setup is possible without explicit error reporting.
- Reset/show operations lock the device list but global atomic counters are reset without coordinating with concurrent updates, so snapshots/resets are best-effort.
- The code assumes `idxd_wq_get_private()` returns a valid `struct iaa_wq *`.

Study notes:
- Per-WQ updates also increment the parent device counters, so device totals are aggregations of WQ traffic.
- `stats_reset` ignores the written value; any write triggers reset.
