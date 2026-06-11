# Research: sources/bpf-next/drivers/spi/spi-rspi.c

Source group: `group-003309-ca3047f89a7a`
Grouped report: `Docs/researches/groups/group-003309-ca3047f89a7a_research.md`

## `sources/bpf-next/drivers/spi/spi-rspi.c`

- Purpose: multi-variant Renesas RSPI/QSPI driver covering legacy SH RSPI, RZ RSPI, and R-Car Gen2 QSPI through an ops table.
- Important symbols/configuration: large register/bit macro set, `struct spi_ops` variant hooks, per-variant ops instances `rspi_ops`, `rspi_rz_ops`, `qspi_ops`, DT match table selecting them.
- Core flow: `rspi_prepare_message()` computes shared message speed/mode state and programs hardware, variant-specific `transfer_one()` implementations perform PIO or DMA, `rspi_unprepare_message()` disables SPI and resets sequencer state.
- Dependencies/integration: SPI core prepare/unprepare hooks, runtime PM, optional reset control from DT, DMAEngine with SH-DMA compatibility helpers, GPIO/native CS via `use_gpio_descriptors`.
- Integration role: consolidates several related controllers under one driver by abstracting register programming and transfer strategy through `spi_ops`; QSPI mode additionally supports dual/quad sequencing with `qspi_setup_sequencer()`.
- Risks: DMA waits are short (`HZ`) and fall back only on setup failure, not runtime timeout; several transfer paths depend on FIFO trigger semantics and exact interrupt behavior; `qspi_setup_sequencer()` only supports up to `QSPI_NUM_SPCMD` mode changes per message.
- Study notes: study the variant split first: legacy RSPI uses `SPCR_TXMD`, RZ uses buffer control reset, QSPI adds mode-dependent sequencer programming and wider transfer semantics.
