# Research: sources/bpf-next/drivers/mmc/host/owl-mmc.c

Source group: `group-002320-9f774bd5f803`
Grouped report: `Docs/researches/groups/group-002320-9f774bd5f803_research.md`

## `sources/bpf-next/drivers/mmc/host/owl-mmc.c`
- Purpose: Actions Semi Owl SD/MMC host driver using an external DMAEngine channel and a mostly synchronous request model.
- Important symbols/configuration: `struct owl_mmc_host` tracks controller base, reset, clock, completions for command/DMA, current request state, and DDR50 mode. Register macros expose Owl-specific command/response/data state machine bits.
- Data/command path: `owl_mmc_request()` optionally prepares DMA, submits DMA, sends the command, then waits synchronously for command completion and DMA completion. `owl_mmc_send_cmd()` derives controller transfer mode from MMC response type and whether data is attached. IRQ handler only signals transfer-end completion.
- Dependencies/integration: MMC core, GPIO CD/RO helpers, DT parsing, reset controller, one external DMA channel named `"mmc"`, and clock programming through `clk_round_rate()`/`clk_set_rate()`.
- Risks: request path blocks waiting for completions instead of using a fully asynchronous state machine; `dma_map_sg()` and `dmaengine_slave_config()` return values are not validated robustly; only 4-bit SD capability is advertised and file explicitly notes missing SDIO support; DDR50 disable path clears the software flag but does not visibly clear the hardware DDR bit.
- Study notes: simpler than most host drivers here; useful to study for the controller’s mode encoding, delay-chain selection by target clock, and how a host driver can expose voltage switching via a single pad-control bit.
