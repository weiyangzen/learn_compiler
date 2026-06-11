# Research: sources/bpf-next/drivers/media/mmc/siano/smssdio.c

Source group: `group-002154-a0b836355ec5`
Grouped report: `Docs/researches/groups/group-002154-a0b836355ec5_research.md`

## `sources/bpf-next/drivers/media/mmc/siano/smssdio.c`
SDIO transport driver for Siano SMS1xxx mobile TV devices, bridging SDIO block I/O and interrupts to the shared `smscore` core. Important symbols are `struct smssdio_device`, `smssdio_sendrequest`, interrupt handler `smssdio_interrupt`, SDIO ID table with board IDs, and probe/remove using `smscore_register_device`, `smscore_start_device`, and endianness helpers. It integrates as a transport/backend driver under the Siano core, using SDIO host claims, fixed 128-byte blocks, and split-message reassembly; risks include interrupt-context buffer handling, `split_cb` race/commented FIXME in remove, alignment assumptions, and Stellar-family exclusion. Study notes: read probe/setup with `smscore` APIs beside the interrupt receive path to understand the transport contract.
