# Research: sources/bpf-next/drivers/spi/spi-amlogic-spisg.c

Source group: `group-003299-09f5f6559989`
Grouped report: `Docs/researches/groups/group-003299-09f5f6559989_research.md`

## `sources/bpf-next/drivers/spi/spi-amlogic-spisg.c`
- Purpose: SPI controller driver for an Amlogic scatter-gather engine that can act as host or target and execute transfers through descriptor chains.
- Important symbols: `struct spisg_descriptor`, `struct spisg_sg_link`, `struct spisg_device`, descriptor field macros in `CFG_START/CFG_BUS`, and IRQ status bits for descriptor/data faults.
- Core logic: `prepare_message()` derives persistent bus/cs config from `spi_device`; `transfer_one_message()` builds one descriptor per transfer plus an optional hold-delay null descriptor, DMA-maps descriptor tables and SG links, submits by writing descriptor-list registers, and waits for IRQ completion.
- Dependencies: regmap MMIO, multiple clocks (`core`, `pclk`, derived `sclk` divider clock), DMA mapping, optional target mode via `devm_spi_alloc_target()`, runtime PM, reset and pinctrl helpers.
- Integration role: general-purpose SPI engine emphasizing DMA/SG throughput rather than spi-mem specialization; supports quad I/O and target abort.
- Risks: `can_dma()` always returns true, so DMA path is unconditional. Descriptor and SG link memory is hand-built and sensitive to alignment/ownership. Error status is collapsed to `-EIO`, so diagnosis depends on external logs or register inspection.
- Study notes: the controller has an explicit semaphore-like ready register (`CFG_READY`) and a “pending” descriptor-list submission model; clock divider registration is done dynamically by creating a child divider clock over `pclk`.
