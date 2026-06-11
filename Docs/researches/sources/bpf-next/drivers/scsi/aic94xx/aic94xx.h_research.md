# Research: sources/bpf-next/drivers/scsi/aic94xx/aic94xx.h

Source group: `group-003176-5cf88011176b`
Grouped report: `Docs/researches/groups/group-003176-5cf88011176b_research.md`

## `sources/bpf-next/drivers/scsi/aic94xx/aic94xx.h`
Purpose: top-level driver header for the aic94xx libsas LLDD, providing logging/debug macros, timeout policy, cache globals, and the cross-file function prototypes used by init, task management, device discovery, and PHY control. Important symbols: `ASD_DRIVER_NAME`, `AIC94XX_SCB_TIMEOUT`, `asd_printk`/`ASD_DPRINTK`, global caches `asd_dma_token_cache` and `asd_ascb_cache`, and the LLDD entry points such as `asd_dev_found`, `asd_execute_task`, `asd_control_phy`. Dependencies are Linux slab/ctype headers plus `scsi/libsas.h`, so this header sits at the libsas boundary. Study note/risk: it intentionally exposes only opaque forward declarations for `asd_ha_struct`/`asd_ascb`, so most behavioral detail lives in `aic94xx_hwi.h` and `aic94xx_sas.h`.
