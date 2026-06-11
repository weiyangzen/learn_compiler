# Research: sources/bpf-next/drivers/regulator/mtk-dvfsrc-regulator.c

Source group: `group-003128-f697b3977e99`
Grouped report: `Docs/researches/groups/group-003128-f697b3977e99_research.md`

## `sources/bpf-next/drivers/regulator/mtk-dvfsrc-regulator.c`
- Purpose: virtual regulator driver exposing DVFSRC-managed voltage levels as regulator devices. It does not touch PMIC registers directly; it forwards selector changes/queries to the MediaTek DVFS resource controller.
- Important symbols: `enum dvfsrc_regulator_id` defines `VCORE` and optional `VSCP`; `dvfsrc_get_cmd()` maps regulator IDs to `enum mtk_dvfsrc_cmd`; `MTK_DVFSRC_VREG` builds minimal `regulator_desc`s backed by voltage tables.
- SoC configuration: per-compatible voltage tables and descriptor sets are provided through `struct dvfsrc_regulator_pdata` for `mt6873`, `mt6893`, `mt8183`, `mt8195`, and `mt8196`.
- Dependencies/integration: depends on `<linux/soc/mediatek/dvfsrc.h>` and on a parent/ancestor device topology where the regulator device’s grandparent is the DVFSRC device used by `mtk_dvfsrc_send_request()` and `mtk_dvfsrc_query_info()`.
- Risks: selectors are DVFSRC performance levels, not raw voltages, so the voltage table and firmware/controller semantics must stay aligned; there are no enable/status/mode operations, only selector-based control.
- Study notes: this is a “control-plane adapter” rather than a hardware regulator driver. The main thing to study is the device-parent walk and per-SoC descriptor data.
