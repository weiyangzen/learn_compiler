# Research: sources/bpf-next/drivers/mmc/core/sd.h

Source group: `group-002315-4bff6d8f1173`
Grouped report: `Docs/researches/groups/group-002315-4bff6d8f1173_research.md`

## `sources/bpf-next/drivers/mmc/core/sd.h`
Purpose: public internal header for SD-core entry points shared across MMC core files. Important symbols: prototypes for CID/CSD/SCR decode, RO detection, setup, max-clock computation, and high-speed switch; exports `sd_type`. Dependencies: forward declarations only, plus `linux/types.h`. Integration role: narrows the SD implementation surface consumed by SDIO/UHS-II paths and possibly other core files. Risks: interface is thin, so behavior contracts live in `.c` files rather than the header. Study notes: the `bool is_sduc` parameter on `mmc_sd_get_csd()` is the only visible hint that SDUC handling is threaded through generic SD init.
