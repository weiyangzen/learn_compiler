# Research: sources/bpf-next/drivers/net/wireless/ath/ath12k/debug.c

Source group: `group-002738-15c2b21ce464`
Grouped report: `Docs/researches/groups/group-002738-15c2b21ce464_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/debug.c`
- Purpose: logging wrappers and optional debug dump helpers.
- Important symbols/config:
  - Always-on: `ath12k_info()`, `ath12k_err()`, `__ath12k_warn()`.
  - `CONFIG_ATH12K_DEBUG` only: `__ath12k_dbg()` and `ath12k_dbg_dump()`.
  - `ath12k_dbg_dump()` formats 16-byte hex lines via `hex_dump_to_buffer`.
- Dependencies: Linux device logging, exported symbols for other modules, global `ath12k_debug_mask`.
- Integration role: standardizes how all ath12k files emit logs and gate verbose output.
- Risks:
  - Debug prints can be hot-path expensive when enabled.
  - `__ath12k_dbg()` accepts `ab == NULL` and falls back to raw `printk`, which broadens call sites but loses device context.
- Study notes: verbose tracing is mask-gated in macro layer from `debug.h`, not inside every call site.
