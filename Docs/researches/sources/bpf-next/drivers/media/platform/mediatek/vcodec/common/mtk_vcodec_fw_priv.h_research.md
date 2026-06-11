# Research: sources/bpf-next/drivers/media/platform/mediatek/vcodec/common/mtk_vcodec_fw_priv.h

Source group: `group-002188-ae7ffc88d040`
Grouped report: `Docs/researches/groups/group-002188-ae7ffc88d040_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/common/mtk_vcodec_fw_priv.h`
- Purpose: private firmware object layout and backend hook declarations.
- Important symbols: `struct mtk_vcodec_fw` stores type, ops, owning platform device or SCP handle, and intended use; `struct mtk_vcodec_fw_ops` defines the backend contract.
- Dependencies/integration: compile-time stub initializers return `-ENODEV` when a backend is disabled, allowing `fw_select()` to stay simple.
- Risks/study notes: both public and private headers leak into decoder code, so the abstraction is not fully opaque inside the subsystem.
