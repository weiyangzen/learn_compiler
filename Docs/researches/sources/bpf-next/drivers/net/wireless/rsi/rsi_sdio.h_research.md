# Research: sources/bpf-next/drivers/net/wireless/rsi/rsi_sdio.h

Source group: `group-002911-c85f525e97d8`
Grouped report: `Docs/researches/groups/group-002911-c85f525e97d8_research.md`

## `sources/bpf-next/drivers/net/wireless/rsi/rsi_sdio.h`
- Purpose: RSI SDIO transport definition header. It names interrupt/status registers, defines SDIO interrupt decoding, and stores transport runtime state for the SDIO device instance.
- Important symbols: `enum sdio_interrupt_type`, `RSI_GET_SDIO_INTERRUPT_TYPE`, register offsets like `RSI_DEVICE_BUFFER_STATUS_REGISTER`, and `struct rsi_91x_sdiodev` with RX thread state and block-size/buffer tracking. Depends on Linux MMC/SDIO headers and `rsi_main.h`.
- Integration/risk/study notes: this is the SDIO glue contract for low-level I/O code elsewhere. Risks are register-constant misuse, transport-specific queue/buffer counters diverging from firmware state, and the macro-based interrupt decoding being easy to misunderstand. Study with the SDIO implementation source that consumes these fields.
