# Research: sources/bpf-next/drivers/hsi/hsi_core.h

Source group: `group-001874-86109fd5334e`
Grouped report: `Docs/researches/groups/group-001874-86109fd5334e_research.md`

## `sources/bpf-next/drivers/hsi/hsi_core.h`
- Purpose: internal HSI core header for board-info bookkeeping.
- Important symbols: `struct hsi_cl_info` wraps `struct hsi_board_info` with a list node; exports `hsi_board_list` for internal framework use.
- Integration role: private glue between `hsi_boardinfo.c` and `hsi_core.c`.
- Study notes: intentionally tiny; it marks the separation between public `<linux/hsi/hsi.h>` APIs and framework-internal data.
