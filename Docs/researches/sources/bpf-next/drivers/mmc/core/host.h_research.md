# Research: sources/bpf-next/drivers/mmc/core/host.h

Source group: `group-002313-51ef5b2dde32`
Grouped report: `Docs/researches/groups/group-002313-51ef5b2dde32_research.md`

## `sources/bpf-next/drivers/mmc/core/host.h`
- Purpose: internal host-layer declarations and small capability/retune helpers.
- Important symbols: prototypes for host-class and retune functions plus inline helpers like `mmc_retune_hold_now()`, `mmc_host_can_cmd23()`, `mmc_host_can_done_complete()`, and timing predicates such as `mmc_card_hs200()`.
- Dependencies: `linux/mmc/host.h` and shared card/host state.
- Integration role: lightweight utility header used throughout the MMC core and block layers.
- Risks/study notes: helpers directly inspect mutable host/card state; callers still need correct locking/claiming discipline from the surrounding core APIs.
