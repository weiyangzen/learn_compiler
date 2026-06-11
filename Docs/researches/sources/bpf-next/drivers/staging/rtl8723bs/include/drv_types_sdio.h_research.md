# Research: sources/bpf-next/drivers/staging/rtl8723bs/include/drv_types_sdio.h

Source group: `group-003348-be905d548318`
Grouped report: `Docs/researches/groups/group-003348-be905d548318_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/include/drv_types_sdio.h`
- Purpose: SDIO-specific per-interface data container.
- Important symbols: `struct sdio_data` with `func_number`, block-mode flags, transfer length, `sdio_func *func`, and IRQ thread pointer.
- Dependencies/integration: embedded in `dvobj_priv` and used throughout `sdio_ops.c`/`sdio_halinit.c`.
- Risks/study notes: minimal wrapper; block sizing here directly shapes port-read/write rounding behavior.
