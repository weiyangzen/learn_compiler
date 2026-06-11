# Research: sources/bpf-next/drivers/spi/spi-cavium-octeon.c

Source group: `group-003302-7ec63dcc1048`
Grouped report: `Docs/researches/groups/group-003302-7ec63dcc1048_research.md`

## `sources/bpf-next/drivers/spi/spi-cavium-octeon.c`
- Purpose: platform-driver wrapper for Cavium Octeon SPI, delegating actual transfer logic to shared Cavium code.
- Important symbols/configuration: `octeon_spi_probe()` allocates host, maps registers, fills `struct octeon_spi` register offsets/system clock, and sets controller callbacks to `octeon_spi_transfer_one_message`.
- Dependencies: platform resource mapping, OF matching, Octeon clock-rate helper `octeon_get_io_clock_rate()`, and shared definitions in `spi-cavium.h`.
- Integration role: provides SoC-specific register base/offset layout for the generic Cavium MPI transfer engine implemented in `spi-cavium.c`.
- Risks: very thin layer, so correctness depends almost entirely on shared code and hardcoded register offsets; only 8-bit words supported.
- Study notes: compare with `spi-cavium-thunderx.c` to see the common/shared split: this file is transport/bus discovery only.
