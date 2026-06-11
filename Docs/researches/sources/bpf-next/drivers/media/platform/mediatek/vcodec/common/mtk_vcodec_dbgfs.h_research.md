# Research: sources/bpf-next/drivers/media/platform/mediatek/vcodec/common/mtk_vcodec_dbgfs.h

Source group: `group-002188-ae7ffc88d040`
Grouped report: `Docs/researches/groups/group-002188-ae7ffc88d040_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/common/mtk_vcodec_dbgfs.h`
- Purpose: debugfs state definitions with `CONFIG_DEBUG_FS` stubs.
- Important symbols: `enum mtk_vdec_dbgfs_log_index`, `struct mtk_vcodec_dbgfs_inst`, and `struct mtk_vcodec_dbgfs`.
- Dependencies/integration: used by decoder device state and common debugfs implementation; no-op inline stubs avoid ifdefs in callers.
- Risks/study notes: caller code can always invoke create/remove/init/deinit, but behavior differs radically by config.
