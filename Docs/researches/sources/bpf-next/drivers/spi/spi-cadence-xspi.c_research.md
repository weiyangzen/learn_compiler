# Research: sources/bpf-next/drivers/spi/spi-cadence-xspi.c

Source group: `group-003302-7ec63dcc1048`
Grouped report: `Docs/researches/groups/group-003302-7ec63dcc1048_research.md`

## `sources/bpf-next/drivers/spi/spi-cadence-xspi.c`
- Purpose: Cadence XSPI flash controller driver centered on STIG command execution plus SDMA-assisted data phases, with a Marvell-overlay variant adding custom clock/PHY/xfer handling.
- Important symbols/configuration: `struct cdns_xspi_dev` holds mapped regions (`iobase`, `auxbase`, `sdmabase`, optional `xferbase`), completions, active CS, and function pointers for SDMA/interrupt handling; command register packing is encoded in many `CDNS_XSPI_CMD_FLD_*` macros; `cdns_xspi_send_stig_command()` is the core mem-op executor.
- Dependencies: SPI-mem core, platform resources by name or index, IRQ/completions, property/fwnode APIs, and optional Marvell-specific PHY/clock overlay registers. No generic DMAengine usage; SDMA is controller-internal.
- Integration role: provides `spi_controller_mem_ops` for normal Cadence and Marvell variants, plus `transfer_one_message` on Marvell overlay for a generic command/xfer path not limited to SPI-mem.
- Risks: command-packing logic is register-layout dense and easy to break; waits on completions are mostly unbounded except low-level polling helpers; Marvell transfer path performs bit reversal and manual qword ring tracking; PHY/DLL lock handling is minimal and failure reporting sparse.
- Study notes: separate the file mentally into three layers: generic STIG mem-op path, Marvell overlay clock/PHY setup, and Marvell `transfer_one_message_b0()` generic transfer path. `cdns_xspi_controller_init()` validates hardware via magic/version/features before registration.
