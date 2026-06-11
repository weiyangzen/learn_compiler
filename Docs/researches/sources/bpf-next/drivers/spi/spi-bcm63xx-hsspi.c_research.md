# Research: sources/bpf-next/drivers/spi/spi-bcm63xx-hsspi.c

Source group: `group-003301-eca559b1f21e`
Grouped report: `Docs/researches/groups/group-003301-eca559b1f21e_research.md`

## `sources/bpf-next/drivers/spi/spi-bcm63xx-hsspi.c`
- Purpose: Broadcom BCM63xx high-speed SPI driver centered on whole-message execution, with an optimization to merge eligible transfer sequences using the controller’s prepend feature.
- Key symbols: `struct bcm63xx_hsspi` stores mutexes, completion, MMIO/fifo pointers, clock state, runtime-configurable `wait_mode` and `xfer_mode`, plus prepend staging state. Sysfs attributes `wait_mode` and `xfer_mode` expose policy knobs.
- Transfer modes: `bcm63xx_prepare_prepend_transfer()` checks if a message can be compressed into a single hardware transaction; `bcm63xx_hsspi_do_prepend_txrx()` executes that fast path. Otherwise `bcm63xx_hsspi_do_dummy_cs_txrx()` uses a dummy-CS polarity hack to keep the real CS effectively asserted across multiple transfers.
- Dependencies/integration: SPI core with `transfer_one_message`, `spi-mem` support only through `.supports_op`, DT `num-cs`, optional reset and PLL clock, runtime PM, sysfs group, completion IRQ or polling wait.
- Risks: the dummy-CS workaround picks `dummy_cs = !spi_get_chipselect(spi, 0)`, which only clearly alternates between CS0 and CS1 despite the driver advertising up to 8 chip selects. Prepend mode supports only narrow message shapes and is bounded by FIFO size, prepend count, and multi-bit start offset limits. User-selected prepend mode can turn otherwise recoverable cases into hard `-EINVAL`.
- Study notes: this file is valuable for understanding Linux SPI message coalescing at the controller-driver level. The driver avoids `transfer_one()` and instead owns message sequencing itself.
