# Research: sources/bpf-next/drivers/mfd/ocelot-spi.c

Source group: `group-002292-d906b1130339`
Grouped report: `Docs/researches/groups/group-002292-d906b1130339_research.md`

## `sources/bpf-next/drivers/mfd/ocelot-spi.c`
- SPI transport for the Ocelot family: configures bus endianness and required read padding through `ocelot_spi_initialize()`, implements a custom regmap bus for 24-bit addresses and optional dummy bytes, creates the CPUORG and GCB regmaps, performs a chip reset, reinitializes SPI config after reset, and then calls `ocelot_core_init()`.
- The key ABI-sensitive details are the byte-order register programming, the speed-derived `spi_padding_bytes`, and the split between address phase, dummy bytes, and payload on reads. Risks/study notes: probe must initialize SPI twice because reset clears the interface config, and the device-detection check compares the whole IF_CFGSTAT value to a synthesized expected value, so undocumented status bits would be problematic.
