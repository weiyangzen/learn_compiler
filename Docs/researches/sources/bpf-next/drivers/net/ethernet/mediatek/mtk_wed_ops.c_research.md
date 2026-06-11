# Research: sources/bpf-next/drivers/net/ethernet/mediatek/mtk_wed_ops.c

Source group: `group-002548-3cf0ec5924ab`
Grouped report: `Docs/researches/groups/group-002548-3cf0ec5924ab_research.md`

## `sources/bpf-next/drivers/net/ethernet/mediatek/mtk_wed_ops.c`
- Purpose: exports the global WED operations hook.
- Important symbols/configuration: `const struct mtk_wed_ops __rcu *mtk_soc_wed_ops;` plus `EXPORT_SYMBOL_GPL`.
- Dependencies/integration: this is the cross-module registration point used by other MediaTek WED pieces through the public `linux/soc/mediatek/mtk_wed.h` interface.
- Risks/study notes: no helper wrappers are provided here, so synchronization and publication discipline are enforced entirely by readers/writers elsewhere.
