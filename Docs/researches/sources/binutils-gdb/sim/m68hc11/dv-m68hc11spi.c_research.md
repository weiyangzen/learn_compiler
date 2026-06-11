# Research: sources/binutils-gdb/sim/m68hc11/dv-m68hc11spi.c

Source group: `group-000627-2b83c34b00da`
Grouped report: `Docs/researches/groups/group-000627-2b83c34b00da_research.md`

## `sources/binutils-gdb/sim/m68hc11/dv-m68hc11spi.c`
- Purpose: simulates the SPI peripheral, including clock scheduling, transfer-complete signaling, and write-collision detection.
- Important symbols/config: `struct m68hc11spi`, `clock`, `mode`, `clk_pin`, `spi_event`, transfer driver `m68hc11spi_clock`, register hooks for `SPCR`, `SPSR`, `SPDR`.
- Dependencies: simulator event APIs, CPU port writes via `m68hc11cpu_set_port`, interrupt update path, and shared register state in `m68hc11_sim_cpu`.
- Integration role: connected to CPU reset and IO register space; uses Port D pin changes to emulate outward SPI signaling while setting `SPIF`/`WCOL` in `SPSR`.
- Risks: read-side flag-clearing seeds `rx_clear_scsr` from `SCSR` instead of `SPSR`; transmit path drives Port D bit 2 while the comment says MOSI is PD3, so pin mapping looks inconsistent; receive data is never meaningfully sourced from an external device, so transfer completion is modeled more than full duplex exchange.
- Study notes: clock rate is modeled at 2x the visible SPI clock so each bit can have start/middle transitions; `SPDR` writes while a transfer is active set `WCOL`.
