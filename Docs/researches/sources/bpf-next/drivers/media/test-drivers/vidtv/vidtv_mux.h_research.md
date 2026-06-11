# Research: sources/bpf-next/drivers/media/test-drivers/vidtv/vidtv_mux.h

Source group: `group-002234-dc628488f2dc`
Grouped report: `Docs/researches/groups/group-002234-dc628488f2dc_research.md`

## `sources/bpf-next/drivers/media/test-drivers/vidtv/vidtv_mux.h`
- Purpose: declares mux timing/state/PID-context structures and init/start/stop APIs.
- Key symbols: `struct vidtv_mux_timing`, `struct vidtv_mux_si`, `struct vidtv_mux_pid_ctx`, `struct vidtv_mux`, `struct vidtv_mux_init_args`.
- Integration/risk/study notes: clarifies ownership of PSI tables, mux buffer, per-PID continuity counters, and workqueue-based streaming loop; this header is the main architectural map for vidtv’s TS generator.
