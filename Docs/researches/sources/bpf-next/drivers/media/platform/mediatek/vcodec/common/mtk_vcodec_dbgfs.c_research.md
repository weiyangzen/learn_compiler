# Research: sources/bpf-next/drivers/media/platform/mediatek/vcodec/common/mtk_vcodec_dbgfs.c

Source group: `group-002188-ae7ffc88d040`
Grouped report: `Docs/researches/groups/group-002188-ae7ffc88d040_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/common/mtk_vcodec_dbgfs.c`
- Purpose: decoder/encoder debugfs plumbing, with decoder-focused instance inspection commands.
- Important symbols: `mtk_vdec_dbgfs_write/read()` implement a tiny text command interface (`-help`, `-picinfo`, `-format`); instance bookkeeping uses `mtk_vcodec_dbgfs_inst` list nodes; `mtk_vcodec_dbgfs_init/deinit()` create/remove debugfs trees.
- Dependencies/integration: depends on decoder/encoder device/context structs and global debug variables from `mtk_vcodec_util.c`; exported helpers are called from open/release/probe/remove paths.
- Risks/study notes: read side allocates output size as `200 * inst_count`, which is heuristic; only decoder path has a richer file interface, encoder init mostly creates global knobs.
