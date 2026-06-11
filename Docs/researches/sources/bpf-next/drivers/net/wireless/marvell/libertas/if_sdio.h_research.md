# Research: sources/bpf-next/drivers/net/wireless/marvell/libertas/if_sdio.h

Source group: `group-002825-5bdde0acdd20`
Grouped report: `Docs/researches/groups/group-002825-5bdde0acdd20_research.md`

## `sources/bpf-next/drivers/net/wireless/marvell/libertas/if_sdio.h`
- Purpose: register map and bit definitions for the Libertas SDIO function.
- Key symbols: register offsets like `IF_SDIO_IOPORT`, `IF_SDIO_STATUS`, `IF_SDIO_SCRATCH`, `IF_SDIO_FW_STATUS`, interrupt bits `IF_SDIO_H_INT_*`, firmware OK magic `IF_SDIO_FIRMWARE_OK`, and wakeup control bits `CONFIGURATION_REG` / `HOST_POWER_UP`.
- Dependencies/integration: consumed almost entirely by `if_sdio.c`; values map directly to card register semantics and firmware boot/status handling.
- Risks/study notes: these constants are hardware ABI; mistakes in status/interrupt bits or scratch-register selection would break boot, RX length decoding, or wakeup.
