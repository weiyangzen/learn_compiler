# Research: sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/ring_mode.c

Source group: `group-002655-c16116659d24`
Grouped report: `Docs/researches/groups/group-002655-c16116659d24_research.md`

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/ring_mode.c`
Purpose: ring-mode-specific descriptor helpers, especially jumbo-frame TX splitting and `des3` management for large buffers and timestamp/jumbo cleanup. Important symbols are `ring_mode_ops`, `jumbo_frm()`, and the `init_desc3`/`refill_desc3`/`clean_desc3` helpers. It depends on `stmmac.h` for queue/private structures and is selected by `hwif.c` or quirks logic when ring mode is active. Risks/study notes: jumbo handling maps multiple DMA fragments manually and advances `cur_tx` mid-frame, so error unwinding is fragile; the code also assumes `des3` is repurposable storage in ring mode.
