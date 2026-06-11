# Research: sources/bpf-next/drivers/media/platform/mediatek/mdp3/mtk-mdp3-core.c

Source group: `group-002188-ae7ffc88d040`
Grouped report: `Docs/researches/groups/group-002188-ae7ffc88d040_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/mdp3/mtk-mdp3-core.c`
- Purpose: platform driver entrypoint for MDP3; probes infra devices, allocates shared state, wires SCP/VPU/CMDQ/V4L2 M2M, and handles suspend/remove paths.
- Important symbols: `mdp_of_ids` selects per-SoC `mtk_mdp_driver_data`; `__get_pdev_by_id()` resolves sibling infra nodes from `mdp_probe_infra`; `mdp_vpu_get_locked()`/`put_locked()` refcount VPU boot/register/init; `mdp_probe()` is the main resource graph constructor.
- Dependencies/integration: uses runtime PM, remoteproc/SCP, MediaTek mutex/CMDQ infrastructure, `mdp_comp_config()`, and `mdp_m2m_device_register()`; `res->start != mdp_con_res` is used to distinguish the “real” controller instance from subcomponent-compatible nodes.
- Risks/study notes: cleanup paths are dense and partially asymmetric (`mdp_remove()` only unregisters the V4L2 device; deeper teardown comes from video-device release); `mdp_mm_subsys_deploy()` assumes sequential `enum mdp_infra_id`; VPU job serialization relies on `job_count` wait logic before suspend and before CMDQ submission.
