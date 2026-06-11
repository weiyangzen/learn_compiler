# Research: sources/bpf-next/drivers/media/platform/mediatek/mdp/mtk_mdp_vpu.c

Source group: `group-002187-b9d8fb8595f4`
Grouped report: `Docs/researches/groups/group-002187-b9d8fb8595f4_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/mdp/mtk_mdp_vpu.c`
- Purpose: VPU communication layer for the legacy MDP driver.
- Important symbols: `mtk_mdp_vpu_ipi_handler()` handles init/process/deinit acknowledgements; `mtk_mdp_vpu_init()`, `mtk_mdp_vpu_deinit()`, and `mtk_mdp_vpu_process()` send packed IPI messages; `mtk_mdp_vpu_handle_init_ack()` maps VPU shared memory into kernel VA.
- Dependencies: VPU platform APIs (`vpu_ipi_register`, `vpu_ipi_send`, `vpu_mapping_dm_addr`) and ABI structs from `mtk_mdp_ipi.h`.
- Integration role: performs the actual RPC between Linux driver and offloaded MDP firmware.
- Risks: synchronous send path only checks `vpu->failure` after send; unknown msg ids are only logged; ABI assumes `ap_inst` round-trips safely through firmware.
- Study notes: `vpulock` serializes all VPU sends at the device level.
