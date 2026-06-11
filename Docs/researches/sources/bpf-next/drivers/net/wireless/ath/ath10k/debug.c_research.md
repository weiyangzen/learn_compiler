# Research: sources/bpf-next/drivers/net/wireless/ath/ath10k/debug.c

Source group: `group-002721-8c67a5e6d94e`
Grouped report: `Docs/researches/groups/group-002721-8c67a5e6d94e_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath10k/debug.c`
- Purpose: runtime diagnostics layer. It provides logging helpers, probe/boot info reporting, debugfs controls, firmware/HTT/TPC stats collection, register/memory peek/poke, crash simulation, packet logging, DFS stats, and misc tuning knobs.
- Important symbols/config:
  - Logging entry points: `ath10k_info`, `ath10k_err`, `ath10k_warn`, plus debug-only `__ath10k_dbg`/`ath10k_dbg_dump`.
  - Boot/reporting helpers: `ath10k_debug_print_hwfw_info()`, `ath10k_debug_print_board_info()`, `ath10k_debug_print_boot_info()`.
  - Debugfs files are created in `ath10k_debug_register()`; availability depends on firmware services and config options.
  - Periodic HTT stats polling is driven by `debug.htt_stats_dwork` and `ath10k_debug_htt_stats_req()`.
- Dependencies/integration:
  - Relies on WMI/HTT/HIF for active device interrogation and control.
  - Stats/event processing integrates with firmware event handlers elsewhere via `ath10k_debug_fw_stats_process()` and TPC processing callbacks.
  - Uses `core.c` recovery entry point for `simulate_fw_crash`, `btcoex`, and `peer_stats` restart-triggering changes.
- Risks:
  - Many debugfs write handlers can directly crash firmware, write registers/memory, or trigger restart; this is intentional but dangerous.
  - Access is state-sensitive; most handlers guard on `ATH10K_STATE_ON`/`UTF`, but behavior still depends on live firmware responsiveness.
  - Large temporary buffers (`vmalloc` up to 1 MiB) and list accumulation for stats can be stress points.
- Study notes:
  - `ath10k_debug_fw_stats_process()` shows how multi-part firmware stats streams are reassembled using implicit start/end heuristics.
  - `ath10k_debug_start()`/`ath10k_debug_stop()` are the runtime hooks tied into normal firmware lifecycle from `core.c`.
  - The file contains both always-built logging and `CONFIG_ATH10K_DEBUGFS`-gated operational tooling; separate those mentally when tracing code paths.
