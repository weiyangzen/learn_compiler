# Research: sources/bpf-next/drivers/media/platform/mediatek/mdp/mtk_mdp_core.c

Source group: `group-002187-b9d8fb8595f4`
Grouped report: `Docs/researches/groups/group-002187-b9d8fb8595f4_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/mdp/mtk_mdp_core.c`
- Purpose: top-level legacy MDP platform driver, component discovery, V4L2/VPU bring-up, watchdog/error handling, and PM callbacks.
- Important symbols: DT match tables for MT8173 and child components; `mtk_mdp_probe()` discovers sibling blocks, allocates workqueues, registers V4L2 and mem2mem devices, binds VPU reset handler, and enables runtime PM.
- Dependencies: `mtk_mdp_comp.*`, `mtk_mdp_m2m.*`, `mtk_vpu.h`, workqueues, V4L2 core, PM runtime.
- Integration role: owns global `struct mtk_mdp_dev`, component list, context list, workqueues, and system/runtime suspend behavior.
- Risks: probe path mixes child-node and sibling-node DT layouts; error unwinding is manual; watchdog reset marks all contexts `MTK_MDP_CTX_ERROR` without buffer-specific recovery.
- Study notes: VPU watchdog callback is indirect: reset handler only queues `wdt_work`, and contexts are failed lazily from that worker.
