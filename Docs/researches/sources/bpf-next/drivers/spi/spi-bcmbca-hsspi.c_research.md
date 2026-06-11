# Research: sources/bpf-next/drivers/spi/spi-bcmbca-hsspi.c

Source group: `group-003301-eca559b1f21e`
Grouped report: `Docs/researches/groups/group-003301-eca559b1f21e_research.md`

## `sources/bpf-next/drivers/spi/spi-bcmbca-hsspi.c`
- Purpose: BCMBCA-specific high-speed SPI driver derived from the BCM63xx HSSPI family, but using an external `spim-ctrl` register block for chip-select override instead of the older dummy-CS/prepend machinery.
- Key symbols: `struct bcmbca_hsspi` keeps mutexes, completion, MMIO bases for both HSSPI and `spim_ctrl`, clocks, FIFO pointer, and polling/IRQ wait mode. `bcmbca_hsspi_set_cs()` drives override bits in `spim_ctrl`. `bcmbca_hsspi_transfer_one()` walks the SPI message and manually preserves or toggles CS between transfers.
- Transfer model: `bcmbca_hsspi_do_txrx()` chunks transfers through the 512-byte FIFO, supports single or dual I/O, and explicitly asserts CS just before starting the first chunk. The controller is used in message mode via `transfer_one_message`.
- Dependencies/integration: SPI core, DT resources `"hsspi"` and `"spim-ctrl"`, clocks/optional PLL fallback, runtime PM, sysfs `wait_mode`, shared IRQ completion.
- Risks: special-casing `cs == 7` skips CS override entirely for an internal voice use case, so behavior is not uniform across all chip selects. There is no prepend optimization or `spi-mem` hook, so flash-oriented workloads rely on generic SPI message execution. `bcmbca_hsspi_wait_cmd()` accepts a `cs` parameter but does not use it.
- Study notes: compared with `spi-bcm63xx-hsspi.c`, this variant trades prepend/dummy-CS complexity for an explicit out-of-band CS control register, making multi-transfer message handling easier to follow.
