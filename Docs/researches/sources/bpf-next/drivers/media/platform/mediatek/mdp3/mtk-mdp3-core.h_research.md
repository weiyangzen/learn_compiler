# Research: sources/bpf-next/drivers/media/platform/mediatek/mdp3/mtk-mdp3-core.h

Source group: `group-002188-ae7ffc88d040`
Grouped report: `Docs/researches/groups/group-002188-ae7ffc88d040_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/mdp3/mtk-mdp3-core.h`
- Purpose: shared MDP3 driver state and platform-data declarations for core, M2M, and VPU code.
- Important symbols: `enum mdp_infra_id`, `mdp_mm_subsys_id`, `mdp_buffer_usage`, `mdp_pipe_id`; `struct mdp_platform_config` and `mtk_mdp_driver_data` hold SoC capability/config tables; `struct mdp_dev` is the global device object.
- Dependencies/integration: pulls in V4L2 M2M, MediaTek MMSYS/mutex APIs, component and VPU headers; `mdp_dev` aggregates component array, command queues, workqueues, V4L2 device nodes, and synchronization primitives shared across the subsystem.
- Risks/study notes: enum ordering is externally relied upon by deployment code and table indexing; `cmdq_clt[MDP_PP_MAX]` and `pp_used` show hard support for at most two parallel pipelines.
