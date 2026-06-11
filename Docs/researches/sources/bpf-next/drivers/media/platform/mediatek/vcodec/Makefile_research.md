# Research: sources/bpf-next/drivers/media/platform/mediatek/vcodec/Makefile

Source group: `group-002188-ae7ffc88d040`
Grouped report: `Docs/researches/groups/group-002188-ae7ffc88d040_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/Makefile`
- Purpose: top-level build composition for the MediaTek vcodec subtree.
- Important symbols/config: always descends into `common/`, `encoder/`, and `decoder/` via `obj-y`.
- Dependencies/integration: assumes subdirectories gate actual objects on Kconfig internally.
- Risks/study notes: even though `encoder/` sources are not in this prompt, the build graph includes them unconditionally as subdirs.
