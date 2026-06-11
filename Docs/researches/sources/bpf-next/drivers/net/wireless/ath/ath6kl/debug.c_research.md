# Research: sources/bpf-next/drivers/net/wireless/ath/ath6kl/debug.c

Source group: `group-002750-4ed49cbbe3e3`
Grouped report: `Docs/researches/groups/group-002750-4ed49cbbe3e3_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath6kl/debug.c`
- Purpose: logging, trace emission, target stats retrieval, and debugfs tooling for runtime inspection and control.
- Important symbols/configuration: `ath6kl_printk/info/err/warn`, `ath6kl_read_tgt_stats`, firmware log queueing (`ath6kl_debug_fwlog_event`), debugfs file handlers for stats/fwlog/register access/roaming/QoS/power parameters, and `CONFIG_ATH6KL_DEBUG` gating most of the file.
- Dependencies: uses `core.h` state, `debug.h` masks/tracing API, `target.h`, WMI command helpers (for stats, roam, keepalive, debug module config, QoS, power settings), debugfs, SKB queues, completions, and kernel string parsing helpers.
- Integration role: exposes a user/kernel control surface through debugfs under the wiphy debugfs directory; also receives firmware-originated roam table and fwlog events asynchronously and wakes waiters through `event_wq` and completions.
- Risks: debugfs register write/read paths can poke raw target memory/registers; several read paths allocate buffers proportional to user `count`; fwlog single-open enforcement is only a boolean flag without explicit locking; many operations block on firmware responses with `WMI_TIMEOUT`.
- ABI/protocol-relevant details: fwlog records are stored as fixed-size slots with little-endian timestamp/length headers; roam-table validation uses `struct_size()` against a WMI-defined packed payload; register dump addresses are translated with `TARG_VTOP`.
- Study notes: the debugfs handlers show which WMI commands exist and how the driver waits for asynchronous firmware replies. `ath6kl_read_tgt_stats` and roam-table retrieval are good examples of the semaphore + flag + waitqueue pattern used across the driver.
