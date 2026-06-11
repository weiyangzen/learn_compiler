# Research: sources/bpf-next/sound/hda/core/local.h

Source group: `group-004227-dfb01a7435e4`
Grouped report: `Docs/researches/groups/group-004227-dfb01a7435e4_research.md`

## `sources/bpf-next/sound/hda/core/local.h`
- Purpose: Private header for HD-audio core-local helpers not exposed as public API.
- Important symbols: sysfs lifecycle hooks `hda_widget_sysfs_*`, bus/device helpers `snd_hdac_bus_add_device()`, `snd_hdac_bus_remove_device()`, `snd_hdac_bus_queue_event()`, verb helpers `snd_hdac_bus_exec_verb()` and `snd_hdac_exec_verb()`, exported `hdac_dev_attr_groups`.
- Dependencies/config: Requires internal `struct hdac_bus`/`struct hdac_device` definitions from surrounding HDA core headers.
- Integration role: Glue header shared across core implementation files such as `regmap.c` and `sysfs.c`.
- Risks: None in-header; but these are internal interfaces, so callers rely on local invariants not documented here.
- Study notes: Useful map of cross-file dependencies inside `sound/hda/core`.
