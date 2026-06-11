# Research: sources/bpf-next/drivers/net/wireless/ti/wlcore/debugfs.c

Source group: `group-002916-c491d8aaa3aa`
Grouped report: `Docs/researches/groups/group-002916-c491d8aaa3aa_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/wlcore/debugfs.c`
- Purpose: exposes runtime observability and a limited set of mutable controls through debugfs, including stats, power-save knobs, RX streaming, fw logging, recovery triggering, and raw device memory access.
- Core helpers: `wl1271_format_buffer()` standardizes small text reads; `wl1271_debugfs_update_stats()` refreshes firmware stats under mutex and runtime PM with a 1 second cache lifetime.
- Important controls: macros generate writable config files for RX IRQ thresholds/timeouts; dedicated handlers manage `dynamic_ps_timeout`, `forced_ps`, beacon/DTIM intervals, split scan timeout, sleep authorization, beacon filtering, and fw logger output. Many writes update `wl->conf` and sometimes immediately reprogram firmware.
- State introspection: `driver_state_read()` and `vifs_state_read()` dump selected `wl`/`wlvif` fields, which is valuable for studying role/link/rate/queue state without tracing every call path.
- Device-memory tooling: `dev_mem_read`/`dev_mem_write` temporarily replace the active address partition, perform aligned raw access, then restore the old partition. This is powerful low-level tooling tightly coupled to `io.c` partitioning.
- Dependencies: relies on `debugfs.h` macros, `pm_runtime`, `acx` helpers, `ps` helpers, TX queue helpers, and `wlcore_debugfs_init()` for chip-specific additions.
- Risks: debugfs writes mutate live driver/firmware state with minimal policy checks; some settings only take effect on later state transitions while others reconfigure immediately; raw memory access can inspect or alter crashed/active firmware memory and depends on alignment/partition correctness.
- Study notes: the debugfs file set is also a good index of which `wl->conf` fields are operationally important enough to tweak live.
