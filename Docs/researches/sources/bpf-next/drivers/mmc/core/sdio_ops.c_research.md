# Research: sources/bpf-next/drivers/mmc/core/sdio_ops.c

Source group: `group-002315-4bff6d8f1173`
Grouped report: `Docs/researches/groups/group-002315-4bff6d8f1173_research.md`

## `sources/bpf-next/drivers/mmc/core/sdio_ops.c`
Purpose: low-level SDIO protocol transactions: CMD5 OCR negotiation, CMD52 direct I/O, CMD53 extended I/O, and CCCR reset. Important symbols: `mmc_send_io_op_cond()`, `mmc_io_rw_direct_host()`, `mmc_io_rw_direct()`, `mmc_io_rw_extended()`, `sdio_reset()`. Dependencies: scatterlist/sg-table construction, `mmc_pre_req()`/`mmc_post_req()`, response decoding with R5 bits, and host max segment size. Integration role: transport substrate below `sdio_io.c`, `sdio.c`, `sdio_cis.c`, and IRQ handling. Risks: CMD53 splits SG only by `max_seg_size`, not by protocol block boundaries beyond the one-request framing; SPI/native response differences are special-cased throughout; `sdio_reset()` falls back to forcing abort bit if the read fails. Study notes: compare this file to `sd_ops.c`: both provide protocol framing, but SDIO uses CMD52/CMD53 and R4/R5 semantics.
