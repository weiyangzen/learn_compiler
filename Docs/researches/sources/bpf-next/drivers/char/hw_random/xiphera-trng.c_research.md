# Research: sources/bpf-next/drivers/char/hw_random/xiphera-trng.c

Source group: `group-001084-3024d23d1645`
Grouped report: `Docs/researches/groups/group-001084-3024d23d1645_research.md`

## `sources/bpf-next/drivers/char/hw_random/xiphera-trng.c`
Driver for Xiphera FPGA TRNG IP with an explicit reset/release/zeroize startup handshake before hwrng registration. The read path is register-protocol driven: when `STATUS_REG` reports `TRNG_NEW_RAND_AVAILABLE`, it reads one 32-bit word from the shared control/data register, sends `HOST_TO_TRNG_READ`, then re-enables generation. Risks/study notes: `wait` is ignored, reads return only immediately available words, and startup success depends on exact magic status values (`TRNG_ACK_RESET`, `TRNG_SUCCESSFUL_STARTUP`, `TRNG_FAILED_STARTUP`).
