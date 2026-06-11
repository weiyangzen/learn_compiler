# Research: sources/bpf-next/drivers/input/mouse/logips2pp.c

Source group: `group-002027-2b4e6041a859`
Grouped report: `Docs/researches/groups/group-002027-2b4e6041a859_research.md`

## `sources/bpf-next/drivers/input/mouse/logips2pp.c`
Purpose: Logitech PS/2++ / PS2T++ extension layer on top of baseline PS/2 mice, adding detection, special packet parsing, smartscroll control, model-based capability setup, and optional 800 dpi mode. Important symbols are `ps2pp_process_byte()`, `ps2pp_cmd()`, `ps2pp_set_smartscroll()`, the `ps2pp_info` model table, `ps2pp_set_model_properties()`, and `ps2pp_detect()`. Dependencies are `psmouse`, `libps2`, input core, and a sysfs attribute (`smartscroll`) created per-device for non-TP3 models. Integration role: `psmouse-base.c` uses this as one of the extended protocol probes after touchpads; when active it still builds on standard 3-byte packets but intercepts Logitech extended encodings. Risks/study notes: model support is table-driven and incomplete by definition, unknown models degrade to warnings, and some enablement sequences are “magic init” style command patterns with weak validation.
