# Research: sources/bpf-next/drivers/soc/amlogic/meson-mx-socinfo.c

Source group: `group-003285-2febf5924e39`
Grouped report: `Docs/researches/groups/group-003285-2febf5924e39_research.md`

## `sources/bpf-next/drivers/soc/amlogic/meson-mx-socinfo.c`
- Purpose: built-in SoC identification for older Meson6/Meson8/Meson8b families using multiple syscon blocks.
- Important symbols: `meson_mx_socinfo_revision()`, `meson_mx_socinfo_soc_id()`, `meson_mx_socinfo_init()`; uses assist, bootrom, and optional analog-top registers to derive name/revision.
- Dependencies/config: syscon lookup by compatible string, optional analog-top node matching, `SOC_BUS`.
- Integration role: older-family counterpart to `meson-gx-socinfo.c`.
- Risks: return type is `const char *` but helpers allocate strings dynamically; failure handling frees with `kfree_const`, so lifetime assumptions depend on those allocation choices.
- Study notes: metal revision affects both the marketed SoC name and displayed revision for Meson8.
