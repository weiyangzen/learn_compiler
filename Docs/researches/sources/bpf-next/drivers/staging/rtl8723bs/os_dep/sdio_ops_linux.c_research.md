# Research: sources/bpf-next/drivers/staging/rtl8723bs/os_dep/sdio_ops_linux.c

Source group: `group-003350-9a9c555e0cfb`
Grouped report: `Docs/researches/groups/group-003350-9a9c555e0cfb_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/os_dep/sdio_ops_linux.c`
- Purpose: low-level Linux SDIO I/O backend; wraps CMD52/CMD53 byte/block reads and writes, plus host-claim handling and repeated-error detection.
- Important symbols: `rtw_sdio_claim_host_needed()`, `rtw_sdio_set_irq_thd()`, `_sd_cmd52_read/write`, `sd_cmd52_read/write`, `sd_read8/sd_read32`, `sd_write8/sd_write32`, `_sd_read/_sd_write`, `sd_read/sd_write`.
- Dependencies/integration: depends on `sdio_func`, `dvobj_priv`, `sdio_data`, and continuous-I/O-error helpers from elsewhere in the driver; designed to avoid `sdio_claim_host()` when already running in the SDIO IRQ thread.
- Risks: surprise-removal detection is folded into I/O retry loops, so transport failures mutate adapter state. Only 32-bit accesses retry aggressively; other widths do not. Callers of underscore-prefixed functions must already hold the host claim.
- Study notes: the key invariant is “claimed host unless in SDIO IRQ thread.” That assumption is central to correctness and reentrancy.
