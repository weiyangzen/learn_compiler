# Research: sources/bpf-next/drivers/gpu/drm/gma500/mid_bios.c

Source group: `group-001642-fedce81a4984`
Grouped report: `Docs/researches/groups/group-001642-fedce81a4984_research.md`

## `sources/bpf-next/drivers/gpu/drm/gma500/mid_bios.c`
- Purpose: reads MID/Oaktrail platform firmware data: fuse settings, PCI revision ID, and GCT/VBT panel data; `mid_chip_setup()` is the public entry point.
- Key symbols/config: `mid_get_fuse_settings()` probes root PCI config windows for MIPI/LVDS fuse state and SKU-derived `core_freq`; `mid_get_vbt_data_*()` parse revision-specific `$GCT` layouts into `dev_priv->gct_data`; `mid_get_vbt_data()` dispatches by `mid_vbt_header.revision`.
- Dependencies/integration/risks: depends on PCI config access, `ioremap`/`memcpy_fromio`, and layout types from `oaktrail.h`; Oaktrail setup uses this before output init. Visible risk: `mid_get_vbt_data_r10()` allocates `panel_count` entries but only copies `sizeof(*gct)` bytes from IO, so only the first record is read before indexing `gct[vbt.primary_panel_idx]`; comments also acknowledge missing `ioremap` failure discipline and split-by-type cleanup.
