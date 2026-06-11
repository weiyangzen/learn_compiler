# Research: sources/bpf-next/drivers/spi/spi-cs42l43.c

Source group: `group-003302-7ec63dcc1048`
Grouped report: `Docs/researches/groups/group-003302-7ec63dcc1048_research.md`

## `sources/bpf-next/drivers/spi/spi-cs42l43.c`
- Purpose: SPI controller driver embedded inside the Cirrus CS42L43 MFD, plus optional creation of downstream amplifier SPI devices through firmware/software-node plumbing.
- Important symbols/configuration: `struct cs42l43_spi` ties the SPI controller to the parent `regmap`; `cs42l43_transfer_one()` sets a clock divisor, configures read/write length registers, starts the transfer, then moves data through 16-byte FIFOs via `cs42l43_spi_tx()`/`_rx()`; `cs42l43_spi_probe()` also synthesizes sidecar `cs35l56` devices when firmware reports them.
- Dependencies: parent CS42L43 MFD/regmap, runtime PM, GPIO/ACPI/OF/fwnode/software-node APIs, SPI core.
- Integration role: this is both a controller driver and a bridge/orchestrator for attached smart amplifiers, especially in ACPI sidecar configurations.
- Risks: transfer path is half-duplex only and picks either TX or RX branch; no mixed full-duplex support; board/device creation logic is firmware-shape dependent and fairly intricate; comments note CS workaround by selecting a nonexistent internal CS when using GPIO CS.
- Study notes: split understanding into controller mechanics vs enumeration mechanics. The sidecar path (`nsidecars`) is as important as the SPI engine itself.
