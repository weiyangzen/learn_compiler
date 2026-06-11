# Research: sources/bpf-next/drivers/gpu/drm/bridge/imx/imx-ldb-helper.c

Source group: `group-001615-2219647882ab`
Grouped report: `Docs/researches/groups/group-001615-2219647882ab_research.md`

## `sources/bpf-next/drivers/gpu/drm/bridge/imx/imx-ldb-helper.c`
- Purpose: reusable helper layer for i.MX LVDS Display Bridge drivers.
- Important symbols/config: helpers for link-type classification, atomic check state capture, bus-format-to-control-bit translation, common enable/disable/attach logic, and DT child/next-bridge discovery.
- Dependencies/integration: exported GPL symbols consumed by platform-specific LDB drivers such as i.MX8QM/QXP; relies on `struct ldb` / `struct ldb_channel` contract from the paired header.
- Risks/study notes: mode-set helper mutates shared `ldb->ldb_ctrl`, so platform drivers must initialize/reset control state carefully before reuse across enable cycles.
