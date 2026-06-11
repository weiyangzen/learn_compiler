# Research: sources/bpf-next/drivers/gpu/drm/tidss/tidss_dispc_regs.h

Source group: `group-001814-7f134f8ca6a4`
Grouped report: `Docs/researches/groups/group-001814-7f134f8ca6a4_research.md`

## `sources/bpf-next/drivers/gpu/drm/tidss/tidss_dispc_regs.h`
- Purpose: register and bitfield catalog for DISPC common, plane, overlay, VP, and OLDI blocks, with indirection for per-SoC common-register offsets.
- Important symbols/config: `enum dispc_common_regs`, `REG()`/`DSS_*`/`DISPC_*` macros, plane/overlay/VP register offsets, and OLDI mode constants (`OLDI_*`, `enum oldi_mode_reg_val`).
- Dependencies/integration: `tidss_dispc.c` relies on this file for almost every MMIO access; common-register macros depend on `dispc_common_regmap` being initialized to the selected SoC table before use.
- Risks/study notes: the split between symbolic register names and runtime-selected offsets is powerful but brittle; wrong common regmap selection corrupts all common-block IO, while plane/VP offsets remain fixed.
