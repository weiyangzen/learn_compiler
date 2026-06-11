# Research: sources/bpf-next/drivers/spi/spi-test.h

Source group: `group-003311-a6c1c1525a31`
Grouped report: `Docs/researches/groups/group-003311-a6c1c1525a31_research.md`

## `sources/bpf-next/drivers/spi/spi-test.h`
- Purpose: header defining the internal test descriptor format used by SPI self-test code.
- Important symbols: `struct spi_test` bundles a `spi_message`, up to four `spi_transfer`s, optional execution overrides (`run_test`, `execute_msg`), iteration controls for transfer length and buffer alignment, fill-pattern metadata, and elapsed timing.
- Configuration details: pseudo-address markers `RX_START`/`TX_START` and helpers `RX(off)`/`TX(off)` indicate logical test buffer positions before later translation. Fill strategies are enumerated as `FILL_*` constants, and length/alignment test presets are exposed via `ITERATE_LEN`, `ITERATE_MAX_LEN`, and `ITERATE_ALIGN`.
- Dependencies/integration: depends only on SPI core types here; external implementation is expected in `spi_test_run_test()`, `spi_test_execute_msg()`, and `spi_test_run_tests()`.
- Risks: the header assumes consumers understand the fake pointer encoding for TX/RX offsets; misuse outside the intended test harness would be unsafe. API is fixed-size and oriented around small transfer lists (`SPI_TEST_MAX_TRANSFERS` = 4).
- Study notes: useful for understanding how SPI controller test vectors are parameterized in-kernel, especially DMA alignment and partial-write validation patterns.
