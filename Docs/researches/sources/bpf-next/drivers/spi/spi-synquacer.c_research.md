# Research: sources/bpf-next/drivers/spi/spi-synquacer.c

Source group: `group-003311-a6c1c1525a31`
Grouped report: `Docs/researches/groups/group-003311-a6c1c1525a31_research.md`

## `sources/bpf-next/drivers/spi/spi-synquacer.c`
- Purpose: Socionext Synquacer HS-SPI master driver with 8/16/24/32-bit word support, dual/quad bus widths, and FIFO/IRQ-driven transfers.
- Important symbols: `struct synquacer_spi` caches last applied bus settings (`cs`, `bpw`, `mode`, `speed`, `bus_width`, `transfer_mode`) to avoid unnecessary reprogramming. `synquacer_spi_config()` programs PCC/FIFO/DMSTART registers; `synquacer_spi_transfer_one()` manages a single transfer and completion wait.
- Configuration details: supports only half-duplex for wider-than-1-bit transfers; full duplex is explicitly rejected unless both RX/TX use 1-bit lanes. The driver opportunistically upgrades 8-bit aligned transfers to 32-bit access to improve FIFO efficiency.
- Dependencies/integration: uses SPI core `set_cs`/`transfer_one`, two IRQ lines (RX and TX), clock from DT or ACPI property (`socionext,ihclk-rate` fallback), optional DT booleans `socionext,set-aces` and `socionext,use-rtm`, plus runtime/system PM.
- Risks: transfer completion is asymmetric: TX waits for FIFO empty IRQ, RX waits for threshold/release IRQ then forcibly stops and flushes RX FIFO into a local scratch buffer. Unsupported BPW values fail at runtime in FIFO helpers rather than earlier in setup.
- Study notes: this driver is register-cache heavy and shows a common optimization pattern: avoid reprogramming hardware when transfer characteristics have not changed.
