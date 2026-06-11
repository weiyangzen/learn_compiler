# Research: sources/bpf-next/drivers/scsi/aic94xx/aic94xx_reg.h

Source group: `group-003176-5cf88011176b`
Grouped report: `Docs/researches/groups/group-003176-5cf88011176b_research.md`

## `sources/bpf-next/drivers/scsi/aic94xx/aic94xx_reg.h`
Purpose: register API header plus inline helpers for OCM access, DDB/SCB site access, atomic DDB updates, DMA-address register writes, context-size discovery, and interrupt enable/disable. Important symbols are `asd_ddbsite_*`, `asd_scbsite_*`, `asd_ddbsite_update_word/byte`, `asd_write_reg_addr`, `asd_get_cmdctx_size`, `asd_get_devctx_size`, and `asd_enable_ints`/`asd_disable_ints`. Dependencies are `aic94xx_reg_def.h` for absolute addresses and bitfields and `aic94xx_hwi.h` for adapter state; integration role is the hardware ABI helper layer consumed heavily by device setup, SCB management, and debug code. Major risk: each DDB/SCB site access performs the `ALTCIOADR`/pointer/`CTXACCESS` sequence via separate locked register calls, not one atomic critical section, so callers need higher-level exclusion to avoid interleaving on the CIO address/pointer registers.
