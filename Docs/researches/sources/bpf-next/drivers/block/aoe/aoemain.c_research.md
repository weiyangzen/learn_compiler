# Research: sources/bpf-next/drivers/block/aoe/aoemain.c

Source group: `group-001059-fbe6b016ecc4`
Grouped report: `Docs/researches/groups/group-001059-fbe6b016ecc4_research.md`

## `sources/bpf-next/drivers/block/aoe/aoemain.c`
Purpose: module init/exit glue for the AoE stack and periodic broadcast discovery.

Important symbols/configuration: global workqueue `aoe_wq`; `discover_timer`; init order in `aoe_init`; reverse cleanup order in `aoe_exit`.

Dependencies/integration: initializes `aoedev`, `aoechr`, `aoeblk`, `aoenet`, `aoecmd`, then registers block major `AOE_MAJOR`; periodic discovery sends `aoecmd_cfg(0xffff, 0xff)` once per minute.

Risks: subsystem init order is strict because later layers depend on earlier allocators/threads; failure paths must unwind partially initialized subsystems correctly.

Study notes: discovery is kicked immediately by calling `discover_timer(&timer)` after `timer_setup`, not by waiting for the first timeout.
