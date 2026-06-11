# Research: sources/bpf-next/drivers/gpu/drm/gma500/psb_device.c

Source group: `group-001642-fedce81a4984`
Grouped report: `Docs/researches/groups/group-001642-fedce81a4984_research.md`

## `sources/bpf-next/drivers/gpu/drm/gma500/psb_device.c`
- Purpose: Poulsbo-specific platform glue: output init, backlight setup, PM init, register save/restore, register map, and `psb_chip_ops`.
- Key symbols/config: `psb_backlight_setup()` computes PWM from VBT backlight info (`dev_priv->lvds_bl`); `psb_init_pm()` tweaks SGX clock gating; `psb_save_display_registers()`/`psb_restore_display_registers()` walk CRTCs/connectors through helper callbacks rather than hardcoding Oaktrail-style register lists.
- Dependencies/integration/risks: selected by the PCI table for Poulsbo devices; setup uses GMBUS, OpRegion init, BIOS parsing, and generic Intel LVDS/SDVO init. Study note: compared with Oaktrail, this file relies more on generic display helper paths and less on custom pipe sequences.
