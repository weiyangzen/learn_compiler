# Research: sources/bpf-next/drivers/reset/reset-k230.c

Source group: `group-003139-9014da6a8851`
Grouped report: `Docs/researches/groups/group-003139-9014da6a8851_research.md`

## `sources/bpf-next/drivers/reset/reset-k230.c`
Purpose: Rich reset controller for K230 with multiple hardware reset types, done bits, write-enable bits, auto-clear behavior, and type-specific delays.

Important symbols/configuration: `k230_resets[]` is the central map: register offset, reset type, done bit, and reset bit per ID. Helpers split behavior across `RST_TYPE_CPU0`, `CPU1`, `FLUSH`, `HW_DONE`, and `SW_DONE`; `k230_rst_update()`, `k230_rst_clear_done()`, and `k230_rst_wait_and_clear_done()` encode the low-level register protocol.

Dependencies/integration: Platform MMIO driver with one resource and spinlock-protected RMW; consumer IDs are plain 1-cell table indices from dt-bindings.

Risks/study notes: Semantics differ sharply by line type: some lines only support `.reset`, some support assert/deassert, one (`RST_SPI2AXI`) flips active polarity relative to the rest of `SW_DONE`, and multiple paths rely on fixed delays even after done-bit polling because done bits are not trusted to fully encode timing completion.
