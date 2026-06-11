# Research: sources/bpf-next/drivers/media/platform/mediatek/vcodec/common/mtk_vcodec_intr.c

Source group: `group-002188-ae7ffc88d040`
Grouped report: `Docs/researches/groups/group-002188-ae7ffc88d040_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/common/mtk_vcodec_intr.c`
- Purpose: common wait-for-hardware-completion helper for decoder and encoder contexts.
- Important symbols: `mtk_vcodec_wait_for_done_ctx()` extracts queue/interrupt state from either dec or enc context, waits with timeout, logs failures, then clears `int_cond/int_type`.
- Dependencies/integration: assumes decoder and encoder structs share the first-field layout needed by the casts performed here.
- Risks/study notes: it derives instance type via `*((int *)priv)`, so struct layout compatibility with `enum mtk_instance_type type` at offset 0 is an implicit contract.
