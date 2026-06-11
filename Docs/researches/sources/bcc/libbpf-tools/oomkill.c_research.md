# Research: sources/bcc/libbpf-tools/oomkill.c

Source group: `group-000067-e53338f5d387`
Grouped report: `Docs/researches/groups/group-000067-e53338f5d387_research.md`

## `sources/bcc/libbpf-tools/oomkill.c`
- **Purpose:** User-space frontend for live OOM kill tracing.
- **Important symbols/configuration:** Uses `ensure_core_btf()` before opening the skeleton, creates the repo’s `bpf_buffer`, and prints timestamped messages including load average when available via `str_loadavg()`. `-v` only controls libbpf debug output.
- **Dependencies/integration/risks:** Depends on `oomkill.skel.h`, `compat.h`, `btf_helpers.h`, and `trace_helpers.h`. Integration is standard open/load/attach/poll. Risks are minimal; main limitation is one-line reporting only, with no structured aggregation or backpressure handling beyond lost-event notices.
