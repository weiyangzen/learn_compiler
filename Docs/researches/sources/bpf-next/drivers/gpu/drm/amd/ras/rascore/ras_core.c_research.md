# Research: sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_core.c

Source group: `group-001609-182bfb5ac1c4`
Grouped report: `Docs/researches/groups/group-001609-182bfb5ac1c4_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_core.c`
Purpose: top-level RAS orchestrator for context lifetime, module init/fini ordering, sequence-number FIFO management, timestamp conversion, notifier wrappers, and common GPU/system queries. Important symbols: `ras_core_create/destroy`, `ras_core_sw_init/hw_init`, `ras_core_get_seqno`, `ras_core_event_notify`, `ras_core_convert_soc_pa_to_cur_nps_pages`; depends on `config->sys_fn` plus ACA/UMC/NBIO/GFX/PSP/EEPROM submodules; integration role is the façade every submodule calls back through; risks: `sw_init` returns early on mid-init failure without local cleanup, many wrappers silently degrade to `0`/`false`, and init paths split between firmware EEPROM and direct EEPROM backends.
