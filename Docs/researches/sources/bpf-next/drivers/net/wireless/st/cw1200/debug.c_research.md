# Research: sources/bpf-next/drivers/net/wireless/st/cw1200/debug.c

Source group: `group-002912-9586cfbea51f`
Grouped report: `Docs/researches/groups/group-002912-9586cfbea51f_research.md`

## `sources/bpf-next/drivers/net/wireless/st/cw1200/debug.c`
- Implements debugfs support for runtime inspection: status dump, firmware counters dump, and a write-only knob to enable raw WSM hex dumps.
- `cw1200_status_show()` prints a broad snapshot: firmware IDs/caps, mode/join state, filter and beacon state, EDCA, PM, HT, queue occupancy, link map state, BH state, WSM command state, and debug counters.
- `cw1200_counters_show()` fetches firmware MIB counters through `wsm_get_counters_table()`. `cw1200_debug_init()` creates the debugfs directory/files and stores `struct cw1200_debug_priv`.
- Depends on debugfs/seq_file plus many shared CW1200 fields, and on WSM getters exposed elsewhere.
- Integration role: operator-facing introspection for the shared core, especially useful for queue/BH/join state debugging.
- Risks/study notes: most reads are observational and lightly synchronized; expect snapshots rather than strictly atomic state. The file exposes how the driver interprets join modes, power-save mode, and queue/link maps.
