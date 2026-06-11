# Research: sources/bpf-next/drivers/net/wireless/ath/carl9170/cmd.h

Source group: `group-002764-61ce7ce21b00`
Grouped report: `Docs/researches/groups/group-002764-61ce7ce21b00_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/carl9170/cmd.h`
Purpose: command-layer declarations plus batching macros for grouped register writes. Important symbols: prototypes for core command helpers, inline `carl9170_flush_cab()` / `carl9170_rx_filter()`, and the `carl9170_regwrite_*` / `carl9170_async_regwrite_*` macro families that pack many writes into one USB command buffer. Dependencies/integration: depends on the flexible command buffer embedded in `struct ar9170` and on firmware command IDs/payload limits from included headers. Risks/study notes: the batching interface is macro-driven control flow with hidden locals and labels; it is efficient but brittle for debugging, and error attribution is intentionally coarse because grouped writes fail as a unit.
