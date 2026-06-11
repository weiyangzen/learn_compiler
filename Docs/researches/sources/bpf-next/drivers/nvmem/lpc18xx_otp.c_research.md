# Research: sources/bpf-next/drivers/nvmem/lpc18xx_otp.c

Source group: `group-002938-09f6b64b08d6`
Grouped report: `Docs/researches/groups/group-002938-09f6b64b08d6_research.md`

## `sources/bpf-next/drivers/nvmem/lpc18xx_otp.c`
Purpose: simple read-only LPC18xx/43xx OTP provider over a small fixed MMIO window.

Important symbols: constants define 4 banks × 4 words; `lpc18xx_otp_read()` returns 32-bit words from the mapped base; probe registers `lpc18xx-otp`.

Dependencies/integration: straightforward OF platform driver with no clock/reset handling and no cell/layout logic.

Risks/study notes: bounds logic uses word counts derived from `bytes >> 2`; consumers are expected to obey the 4-byte stride/word-size contract.
