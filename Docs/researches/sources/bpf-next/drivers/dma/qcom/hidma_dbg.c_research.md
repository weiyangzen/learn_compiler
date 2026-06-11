# Research: sources/bpf-next/drivers/dma/qcom/hidma_dbg.c

Source group: `group-001269-05daa71c52b1`
Grouped report: `Docs/researches/groups/group-001269-05daa71c52b1_research.md`

## `sources/bpf-next/drivers/dma/qcom/hidma_dbg.c`
- Purpose: debugfs diagnostics for HIDMA virtual channel and low-level device state.
- Important symbols/configuration: `hidma_ll_chstats()` dumps one TRE shadow plus decoded src/dst/len; `hidma_ll_devstats()` dumps ring pointers/state; `hidma_debug_init()` creates a per-device debugfs directory with per-channel `stats` files and a top-level `stats`.
- Dependencies: debugfs, seq_file helpers via `DEFINE_SHOW_ATTRIBUTE`, runtime PM, internal `hidma.h` structs.
- Integration role: complements `hidma.c` by letting operators inspect queued/active/completed descriptors and low-level ring bookkeeping without touching hardware registers directly elsewhere.
- Risks: uses runtime PM during seq_file reads, so stalled PM transitions will affect observability; debug output includes raw kernel pointers and DMA addresses, appropriate for debugfs but sensitive.
- Study notes: per-channel directories are named dynamically from current DMAEngine channel list order, not hardware channel IDs.
