# Research: sources/bpf-next/drivers/media/platform/mediatek/vcodec/common/mtk_vcodec_fw_scp.c

Source group: `group-002188-ae7ffc88d040`
Grouped report: `Docs/researches/groups/group-002188-ae7ffc88d040_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/common/mtk_vcodec_fw_scp.c`
- Purpose: SCP-backed implementation of the firmware abstraction.
- Important symbols: ops table uses `rproc_boot`, `scp_get_*_hw_capa`, `scp_mapping_dm_addr`, `scp_ipi_register/send`, and `scp_put`; `mtk_vcodec_fw_scp_init()` resolves the parent device’s SCP handle and allocates the wrapper.
- Dependencies/integration: selected when DT exposes `mediatek,scp` and Kconfig builds SCP support.
- Risks/study notes: init returns `-EPROBE_DEFER` if `scp_get()` fails; log messages omit newlines and are terse; `name` argument to `ipi_register` is ignored because SCP API signature differs.
