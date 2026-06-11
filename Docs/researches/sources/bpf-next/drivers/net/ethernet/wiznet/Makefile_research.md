# Research: sources/bpf-next/drivers/net/ethernet/wiznet/Makefile

Source group: `group-002675-c6eac9e35df6`
Grouped report: `Docs/researches/groups/group-002675-c6eac9e35df6_research.md`

## `sources/bpf-next/drivers/net/ethernet/wiznet/Makefile`
Purpose: build wiring for WIZnet drivers.

Important symbols/configuration:
- Builds `w5100.o`, `w5100-spi.o`, and `w5300.o` under their corresponding Kconfig symbols.

Dependencies:
- Mirrors the Kconfig symbols in the same directory.

Integration role:
- Separates common W5100 core logic (`w5100.o`) from its SPI frontend (`w5100-spi.o`).

Risks:
- None beyond the expected symbol-to-object coupling.

Study notes:
- `w5100-spi.o` depends on exported symbols from `w5100.o`, so build/link ordering through Kbuild matters.
