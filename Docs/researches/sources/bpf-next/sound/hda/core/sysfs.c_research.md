# Research: sources/bpf-next/sound/hda/core/sysfs.c

Source group: `group-004227-dfb01a7435e4`
Grouped report: `Docs/researches/groups/group-004227-dfb01a7435e4_research.md`

## `sources/bpf-next/sound/hda/core/sysfs.c`
- Purpose: Sysfs exposure for HD-audio codec identity and per-widget capability tree under a `widgets/` directory.
- Important symbols: codec attributes via `CODEC_ATTR*` macros, `hdac_dev_attr_groups`, widget attribute dispatch (`widget_attr_show/store`), widget data readers like `caps_show()`, `pin_cfg_show()`, `connections_show()`, and tree lifecycle `hda_widget_sysfs_init()/exit()/reinit()`.
- Dependencies/config: Uses kobject/sysfs APIs and HDA query helpers like `snd_hdac_get_wcaps()`, `snd_hdac_read_parm()`, `snd_hdac_get_connections()`, `snd_hdac_read()`.
- Integration role: Lets userspace inspect codec topology and capabilities in sysfs, including dynamic reinitialization when node ranges change.
- Risks: Tree creation/reinit has multiple allocation points; cleanup paths rely on `widget_tree_free()`. `hda_widget_sysfs_reinit()` reuses existing node kobjects selectively, so callers must hold `codec->widget_lock` as documented.
- Study notes: Widget directories are named by hex NID, and different attribute groups are used for generic nodes vs the AFG node.
