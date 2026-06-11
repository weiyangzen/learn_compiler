# Research: sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_drv.c

Source group: `group-002204-3a9a737aab07`
Grouped report: `Docs/researches/groups/group-002204-3a9a737aab07_research.md`

## `sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_drv.c`
This is the top-level VSP1 platform driver: probe/remove, IP-version matching, IRQ handling, PM/runtime-PM, device reset/init, entity creation, and choosing between UAPI media-graph mode versus internal DRM/VSPX mode. Important symbols are `vsp1_device_infos[]`, `vsp1_create_entities()`, `vsp1_device_init()`, `vsp1_irq_handler()`, and the PM ops; the main integration role is orchestration, and the key study note is that feature flags and `uapi` completely shape which entities exist and how the subsystem is exposed.
