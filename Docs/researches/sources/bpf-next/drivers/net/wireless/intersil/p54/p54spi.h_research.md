# Research: sources/bpf-next/drivers/net/wireless/intersil/p54/p54spi.h

Source group: `group-002823-179c04333f3c`
Grouped report: `Docs/researches/groups/group-002823-179c04333f3c_research.md`

## `sources/bpf-next/drivers/net/wireless/intersil/p54/p54spi.h`
Purpose: SPI transport register map and private state for `p54spi`. Important symbols: SPI address constants, interrupt/status bits, DMA write control values, `struct p54s_tx_info`, and `struct p54s_priv` containing common state, work item, mutex/completion, TX list, firmware state, and firmware blob pointer. Integration role: shared definition point for the SPI front-end implementation. Risks/study notes: many constants encode protocol-level semantics rather than generic SPI behavior; `fw_state` transitions are central to safe worker/start/stop sequencing.
