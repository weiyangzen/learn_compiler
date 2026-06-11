# Research: sources/bpf-next/drivers/input/misc/ideapad_slidebar.c

Source group: `group-002022-9091d7452fe9`
Grouped report: `Docs/researches/groups/group-002022-9091d7452fe9_research.md`

## `sources/bpf-next/drivers/input/misc/ideapad_slidebar.c`
- Purpose/flow: Reverse-engineered slidebar driver for certain Lenovo IdeaPads; it talks to fixed I/O ports, installs an i8042 filter to intercept special scan codes, reports `BTN_TOUCH` and `ABS_X`, and exposes a raw `slidebar_mode` sysfs control.
- Key symbols/config/deps/study: `slidebar_pos_get()/mode_get()/mode_set()`, `slidebar_i8042_filter()`, `IDEAPAD_BASE` I/O ports, DMI gating plus `force` module parameter, and manual platform device/driver registration are the important integration points. Risk/study note: the implementation is single-instance global state and depends on undocumented EC/KBC behavior, so the sysfs mode byte is intentionally passed through with minimal interpretation.
