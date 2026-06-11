# Research: sources/bpf-next/drivers/mmc/core/sd_ops.c

Source group: `group-002315-4bff6d8f1173`
Grouped report: `Docs/researches/groups/group-002315-4bff6d8f1173_research.md`

## `sources/bpf-next/drivers/mmc/core/sd_ops.c`
Purpose: low-level SD command helpers for APP commands, OCR negotiation, relative address assignment, SCR/SSR/switch transactions, and SD Express probing via CMD8 PCIe bits. Important symbols: `mmc_app_cmd()`, `mmc_wait_for_app_cmd()`, `mmc_send_app_op_cond()`, `mmc_send_if_cond[_pcie]()`, `mmc_send_relative_addr()`, `mmc_app_send_scr()`, `mmc_sd_switch()`, `mmc_app_sd_status()`, `mmc_send_ext_addr()`. Dependencies: `mmc_wait_for_cmd()`, `mmc_wait_for_req()`, `__mmc_poll_for_busy()`, scatterlists, and protocol constants from `<linux/mmc/sd.h>`. Integration role: command transport layer used heavily by `sd.c`, `sdio.c`, and UHS-II code, separating protocol framing from policy. Risks: APP commands rely on repeated CMD55 wrapping and SPI/native response differences; `mmc_send_if_cond_pcie()` can mutate `host->ios.timing` and invoke `host->ops->init_sd_express()` during probing, so it is more than a pure query helper. Study notes: compare `mmc_send_app_op_cond()` polling with `mmc_send_io_op_cond()` in SDIO to understand memory vs I/O card reset semantics.
