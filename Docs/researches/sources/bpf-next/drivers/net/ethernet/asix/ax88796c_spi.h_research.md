# Research: sources/bpf-next/drivers/net/ethernet/asix/ax88796c_spi.h

Source group: `group-002395-eb3be5e59b59`
Grouped report: `Docs/researches/groups/group-002395-eb3be5e59b59_research.md`

## `sources/bpf-next/drivers/net/ethernet/asix/ax88796c_spi.h`
- Purpose: AX88796C SPI protocol definitions and transport abstraction.
- Important symbols: opcode constants such as `AX_SPICMD_READ_RXQ` and `AX_SPICMD_WRITE_REG`, `struct axspi_data`, `struct spi_status`, and inline wrappers `AX_READ`, `AX_WRITE`, `AX_READ_STATUS`, `AX_WAKEUP`.
- Dependencies: generic SPI and type headers.
- Integration role: hides raw SPI command construction from the higher driver layers and standardizes register/status access.
- Risks/study notes: `comp` changes command length and dummy-cycle behavior, so transport and higher-level framing must stay consistent; fixed 6-byte command/rx buffers mean protocol extensions would need header changes.
