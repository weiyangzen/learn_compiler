# Research: sources/bpf-next/include/linux/soc/mediatek/mtk-mutex.h

Source group: `group-003813-b8b924539ea2`
Grouped report: `Docs/researches/groups/group-003813-b8b924539ea2_research.md`

## `sources/bpf-next/include/linux/soc/mediatek/mtk-mutex.h`
- Purpose: API for MediaTek display/multimedia hardware mutex control.
- Important symbols: opaque `struct mtk_mutex`, module and SOF index enums, and lifecycle/control functions such as `get`, `prepare`, `add_comp`, `enable`, `enable_by_cmdq`, `write_mod`, and `write_sof`.
- Dependencies/integration: callers add DDP components and module indices to a mutex instance to synchronize display/MDP pipelines, optionally via CMDQ.
- Risks/study notes: this header references `enum mtk_ddp_comp_id` without declaring or including it, so consumers need correct include ordering. `void *pkt` in `mtk_mutex_enable_by_cmdq()` weakens type safety compared with other CMDQ-facing APIs.
