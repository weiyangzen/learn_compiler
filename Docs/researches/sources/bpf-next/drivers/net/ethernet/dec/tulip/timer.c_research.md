# Research: sources/bpf-next/drivers/net/ethernet/dec/tulip/timer.c

Source group: `group-002444-23d960311936`
Grouped report: `Docs/researches/groups/group-002444-23d960311936_research.md`

## `sources/bpf-next/drivers/net/ethernet/dec/tulip/timer.c`
- Purpose: shared media-monitor/timer logic for Tulip variants, plus small chip-specific timer callbacks for Macronix and Comet.
- Important symbols: `tulip_media_task()`, `mxic_timer()`, `comet_timer()`. `tulip_media_task()` is the main deferred state machine for media sensing and timeout recovery.
- Dependencies/integration: scheduled by `tulip_timer()` in `tulip_core.c`, uses `tp->mtable`, `tulip_select_media()`, `tulip_check_duplex()`, `tulip_restart_rxtx()`, and `tulip_tx_timeout_complete()`.
- Risks: media switching is table-driven and branchy, with `goto`-based fallback (`select_next_media`, `actually_mii`). Behavior depends on EEPROM correctness and `medialock`. Timeout recovery is folded into the same worker, so media and error recovery are coupled.
- Study notes: read this after `media.c`; `tulip_media_task()` is the runtime consumer of the media table and link checks established there.
