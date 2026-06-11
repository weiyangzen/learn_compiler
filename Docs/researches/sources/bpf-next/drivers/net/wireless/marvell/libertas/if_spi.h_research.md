# Research: sources/bpf-next/drivers/net/wireless/marvell/libertas/if_spi.h

Source group: `group-002825-5bdde0acdd20`
Grouped report: `Docs/researches/groups/group-002825-5bdde0acdd20_research.md`

## `sources/bpf-next/drivers/net/wireless/marvell/libertas/if_spi.h`
- Purpose: SPI/SPU register definitions, interrupt masks, bus-mode flags, and firmware-loader constants for the SPI transport.
- Key symbols: `IF_SPI_*` register offsets, `IF_SPI_HIST_*`/`HISM_*`/`CIC_*` interrupt bits, `IF_SPI_BUS_MODE_*`, `HELPER_FW_LOAD_CHUNK_SZ`, `SUCCESSFUL_FW_DOWNLOAD_MAGIC`, and device-ID extraction macros.
- Dependencies/integration: used by `if_spi.c`; values encode the on-wire SPI control protocol and firmware-download handshake.
- Risks/study notes: register meanings are transport ABI; bus-mode flags and delay-register interpretation are especially important because `if_spi.c` switches modes dynamically after probing delay capabilities.
