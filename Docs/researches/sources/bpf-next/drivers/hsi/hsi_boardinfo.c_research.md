# Research: sources/bpf-next/drivers/hsi/hsi_boardinfo.c

Source group: `group-001874-86109fd5334e`
Grouped report: `Docs/researches/groups/group-001874-86109fd5334e_research.md`

## `sources/bpf-next/drivers/hsi/hsi_boardinfo.c`
- Purpose: board-file registration helper for statically declared HSI clients.
- Important symbols: global `hsi_board_list` and `hsi_register_board_info()`, which copies an array of `struct hsi_board_info` into internal `struct hsi_cl_info` nodes.
- Dependencies/integration: used by the HSI core to populate clients in `hsi_scan_board_info()` once controllers/ports are registered.
- Risks/study notes: append-only initialization path, no unregister counterpart here. The code is intentionally minimal: allocation plus list population.
